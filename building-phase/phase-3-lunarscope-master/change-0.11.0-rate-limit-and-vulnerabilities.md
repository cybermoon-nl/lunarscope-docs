# Change 0.11.0: rate limiting, known vulnerabilities (NVD/OSV), modules in the master repo

Versions: master 0.11.0, agent 0.6.0, modules 0.3.0. Date: 2026-11-30.

## 1. Rate limiting on the agent side of the master

### Problem

The dashboard login has had a lockout since 0.4.1, but the agent API had no
limit (architecture-as-built, section 8, item 3):

- Anyone could guess API keys without a limit.
- One broken or taken-over agent could flood the master.
- The agent download (a few MB) could be fetched endlessly.

### Fix: `src/rate_limit.rs`

The limits are token buckets kept in memory, one per key. A request takes
one token. With none left, the master answers **429** with `Retry-After`
(seconds).

| Limit | Key | Burst | Refill |
|-------|-----|-------|--------|
| Requests per agent (`AuthenticatedAgent`) | agent id | 1000 | 5 per second |
| Wrong or missing API keys, and the admin token for `register-agent` | client address | 20 | 20 per 10 minutes |
| Agent download `/downloads/lunarscope-agent` | client address | 10 | 1 per minute |

- **Wrong keys:** once an address has spent its 20 failures, even the right
  key is refused (429) until the bucket has refilled. Guessing stays
  pointless, and a right key never counts as a failure.
- **Per agent:** a scan cycle sends one POST per finding, so a burst of 1000
  is allowed. Normally an agent sends one configuration poll per minute.
- **Client address:** the TCP peer. When the peer is localhost (Caddy in
  front), the master uses the last `X-Forwarded-For` entry instead. This is
  the same rule as the login lockout (`client_address`).
- **Memory:** each limiter remembers at most 10,000 keys. Beyond that, idle
  (full) buckets are forgotten.
- `ApiError` got a `retry_after` field, which sets the `Retry-After` header.

## 2. Known vulnerabilities in packages (NVD/OSV): `vuln_scan`

### Why

SQ1 named "package and dependency vulnerabilities against a CVE database"
as the most important check. Until now `package_scan` only said *that*
updates were waiting, not *which known vulnerabilities* they fix.

### Design choice: only the master looks things up

The agent sends its package list to its own master. Only the master asks
OSV.dev.

- **Why OSV.dev:** it combines the NVD's CVEs with the Ubuntu and Debian
  security trackers. It also gives the version that fixes each issue *for
  that release*. The NVD alone does not know Ubuntu's patched versions.
- **Why only the master:**
  - Customer servers keep talking only to their master, so they need no
    internet access and no extra firewall rule.
  - Only package names, versions and the release are sent, never host
    names.
  - One cache serves all servers.

### Agent 0.6.0 and modules 0.3.0

- **`lunarscope_modules::inventory`:** reads `/etc/os-release` (ID and
  VERSION_ID) and asks dpkg for the installed packages:
  `dpkg-query -W -f '${db:Status-Abbrev}\t${source:Package}\t${source:Version}'`.
  - It keeps only installed (`ii`) **source** packages, deduplicated, at
    most 20,000.
  - Source packages are used because Debian and Ubuntu publish per source
    package (`openssl`, not `libssl3t64`).
- **Agent:** when the master has `vuln_scan` on, the agent sends
  `POST /api/inventory` after every scan with
  `{agent_id, os_id, os_version, packages:[{name, version}]}`.
  - Without dpkg it only logs a line.
  - `vuln_scan` is not a scan module, so `modules_for` skips it without a
    warning.
  - An older master answers 404, and the agent logs that.

### Master: `src/vulns.rs` and migration 0015

- **Migration 0015:** adds the scan `vuln_scan`, on for every agent like the
  other built-in scans. It also adds three tables:
  - `inventories`: OS, when received, when checked, last error;
  - `agent_packages`;
  - `osv_vulns`: a cache of OSV records, refreshed after 7 days.
- **`POST /api/inventory`:**
  - The request needs a valid agent key, its own agent id, and fields of 1
    to 128 printable characters. It may list at most 20,000 packages
    (body at most 4 MB).
  - If `vuln_scan` is off for that agent, the master answers 204 and
    stores nothing.
  - Otherwise it stores the list, answers 202, and runs the lookup in the
    background.
- **The lookup:**
  - It runs one at a time.
  - Ecosystem: `Ubuntu:24.04:LTS` (an even year plus `.04` is LTS),
    `Ubuntu:24.10`, `Debian:12`. Other systems give an "unsupported"
    finding.
  - It calls `POST /v1/querybatch` with at most 1000 packages per request.
    Then it calls `GET /v1/vulns/{id}` for each record that isn't in the
    cache yet.
- **Severity:** the distribution's own rating (the Ubuntu priority, the
  Debian urgency), otherwise the record's rating, otherwise Medium.
- **Findings** use `scan_type` `vuln_scan`:

  | Check | When | Severity |
  |-------|------|----------|
  | `vuln_<package>` | Vulnerabilities that an update fixes. Lists the CVE ids (at most 5, then "+n more"), the fixed version and a link to the NVD page of the worst CVE. | Worst among them |
  | `vuln_unfixed` | Vulnerabilities without a fix from the distribution yet: one finding for all of them, because there is nothing to install. | Low |
  | `vuln_none` | Nothing that an update fixes. | Pass |
  | `vuln_lookup` | The lookup failed: OSV.dev unreachable, an unsupported system, or `--osv-url off`. Earlier findings stay. | Low |

  After a successful lookup, the old `vuln_<package>` findings of fixed
  packages are removed (`remove_missing_checks`).
- **`--osv-url <url|off>`:** the default is `https://api.osv.dev`. An
  `http://` URL is only allowed for localhost (tests). The startup log
  shows the setting.
- **Texts:** EN/NL texts for `vuln_none`, `vuln_unfixed` and `vuln_lookup`.
  `vuln_<package>` shows the master's description (package and CVE ids),
  in English.

## 3. The modules in the master repo

The `lunarscope-modules` crate now lives in `lunarscope-master/modules/`.

- It is a standalone crate with its own `Cargo.lock` and `deny.toml`, not
  a workspace.
- The agent depends on it via git:
  `git = ".../lunarscope-master", tag = "modules-v0.3.0"`.
- **CI:** new jobs in the master CI for modules: lint, test, and a
  dependency check with cargo-deny and cargo-audit. The agent CI now
  rewrites the URL for `lunarscope-master`. The `MODULES_READ_TOKEN`
  secret must have read access to `lunarscope-master`.
- **Dependabot:** a cargo entry for `/modules`.
- The `lunarscope-modules` repo can be archived. Its history stays there.
- A sub-agent added the SQ1 modules at the same time; see
  [change-0.3.0-sq1-checks](../phase-1-lunarscope-modules/change-0.3.0-sq1-checks.md).

## 4. CI and dependencies

- **Images:** the gitleaks and semgrep images are pinned by version and
  digest:
  - `zricethezav/gitleaks:v8.30.1@sha256:c00b6bd0…`
  - `semgrep/semgrep:1.186.0@sha256:6e1b0434…`

  1.187.0 was still inside the 7-day cooldown. Dependabot doesn't update
  `container:` images, so a comment shows the command to look up a new
  digest.
- **Dependabot major bumps:** applied directly in the workflows, pinned by
  SHA:
  - checkout v7.0.1
  - cache v6.1.0
  - upload-artifact v7.0.2
  - action-gh-release v3.0.4

  These all run on Node 24, so the self-hosted runner needs version
  2.327.1 or newer. None of the breaking changes affect our use. The
  Dependabot PRs can be closed after the merge.
- **uuid:** 1.29.0 → 1.29.2 (Dependabot PR #7).

## Checks

| Check | Result |
|-------|--------|
| Master `cargo test` | 403/403 (rate_limit: 9 tests, 4 of them through the router; vulns: 8 tests, 3 with a fake OSV.dev over real HTTP) |
| Modules `cargo test` | 113 + 8 (inventory: 4 new) |
| Agent `cargo test` (against the local modules) | 80/80 (new: `the_package_list_goes_to_the_master`, `vuln_scan_is_no_module_but_asks_for_the_package_list`) |
| fmt and clippy `-D warnings` (all three) | clean |

Mutation checks (each change made, the tests run, the change reverted):

| # | Mutation | Caught |
|---|----------|--------|
| R1 | Don't count wrong keys | yes |
| R2 | Agent limit only checks, doesn't take | yes |
| R3 | Bucket allows a request below 1 token | yes (4 tests) |
| R4 | Bucket not capped at its capacity | yes |
| R5 | Downloads unlimited | yes |
| V1 | Severity from CVSS instead of the Ubuntu priority | yes (3 tests) |
| V2 | Fixed version of another release | **only after** reordering the test data (the 24.04 entry happened to be last) |
| V3 | Every .04 release counted as LTS | yes |
| V4 | A failed lookup wipes the findings | yes |
| V5 | No cache | yes |
| V6 | Inventory stored even with the scan off | yes |
| V7 | Severity not the worst | yes |

Live test on 127.0.0.1:3081 (release build, fresh database,
`--osv-url off`):

| What | Result |
|------|--------|
| 20 wrong keys from one address, then the right key | 20 × 401, then `429`, `Retry-After: 30` |
| 11 agent downloads | 10 × 200, then 429 |
| Inventory (2 Ubuntu packages, another address via X-Forwarded-For) | 202, 2 packages stored, finding `vuln_lookup` "switched off on the master" |

## Open points

- **A real OSV.dev lookup has not been tested.** `api.osv.dev` was not
  reachable from the development sandbox. The record format in the tests
  follows the OSV schema and real Ubuntu and Debian records.
  - Check it on the demo server: run a scan, then look for `vuln_*`
    findings and run `journalctl -u lunarscope-demo | grep vulnerab`.
- OSV can split one package's very long vulnerability list over pages
  (`next_page_token`). Only the first page is read.
- `vuln_<package>` descriptions are in English only.
- Ubuntu Pro (ESM) fixes are not taken into account.
