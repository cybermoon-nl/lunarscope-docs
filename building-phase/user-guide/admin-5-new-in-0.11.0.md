# Administrator 5: new in master 0.11.0 (rate limiting and vulnerability lookup)

**Date:** 2026-11-30 | **Master:** 0.11.0 | **Agent:** 0.6.0

Two features, both new in master 0.11.0. Details and tests:
[change-0.11.0-rate-limit-and-vulnerabilities.md](../phase-3-lunarscope-master/change-0.11.0-rate-limit-and-vulnerabilities.md).

## Rate limiting on the agent API (new in master 0.11.0)

The agent API answers **429 Too Many Requests** when too much is asked in a
short time. The limits are kept in memory (they start fresh after a restart).

| Limit | Value |
|-------|-------|
| Requests per agent | burst of 1000, refilled at 5 per second |
| Failed API keys (and admin tokens) per client address | 20 per 10 minutes. After that, 429 **even with the right key**, with a `Retry-After` header (seconds) |
| Agent downloads (`/downloads/lunarscope-agent`) per address | 10, then 1 per minute |

- **Normal agents never hit these limits.** An agent sends a few requests a day
  and polls its configuration about once a minute.
- **Client address:** the TCP peer. When the peer is the machine itself (Caddy),
  the last `X-Forwarded-For` entry is used, as for the dashboard login.
- **If you see 429:** a wrong key is being tried from that address (an agent
  with a removed or reconnected key, a script, or an attacker), or many installs
  run from one address (for example many servers behind one company router).
  Wait for `Retry-After` seconds. Fix the agent key with "Reconnect server".
- The dashboard login lockout (5 wrong passwords per address per minute) is
  unchanged.
- There is no option to change the limits.

## Vulnerability lookup, `vuln_scan` (new in master 0.11.0)

`vuln_scan` finds **known vulnerabilities** (CVE ids) in installed software.
The "Software updates" scan only says that updates are waiting. `vuln_scan` says
which package has which vulnerability, and which version fixes it.

**It is on for every server by default** (migration 0015). Switch it off per
server under Servers, "Change what is checked".

**How it works**

1. After each scan, an agent of version **0.6.0 or newer** sends its list of
   installed source packages (names and versions, from `dpkg`) and the system
   release to the master (`POST /api/inventory`). Older agents skip this.
2. **Only the master** contacts [OSV.dev](https://osv.dev). Agents never do. The
   master asks in batches, fetches the details, caches answers for **7 days**
   and does one lookup at a time.
3. Only package names, package versions and the distribution release (for
   example `Ubuntu:24.04:LTS`) are sent to OSV.dev. **Host names are never
   sent.**
4. Supported systems: **Ubuntu** and **Debian**.

**Option:** `--osv-url <url|off>`. Default `https://api.osv.dev`. Use `off` to
disable the lookup completely (the master then never contacts OSV.dev). Needs
outbound HTTPS from the master when on. See [guide 1](admin-1-install-master.md).

**Findings** (what users see)

| Finding | Severity | Meaning |
|---------|----------|---------|
| `vuln_<package>` (one per package) | worst of its vulnerabilities (from the Ubuntu priority or Debian urgency; Medium if unknown) | The package has vulnerabilities that an update fixes. The text lists the CVE ids. The fix: `apt upgrade`, the fixed version, and an NVD link per CVE (`https://nvd.nist.gov/vuln/detail/CVE-...`) |
| `vuln_unfixed` | Low | Vulnerabilities exist, but the distribution has no fix yet |
| `vuln_none` | Pass | No known vulnerabilities |
| `vuln_lookup` | Low | The lookup could not be done: OSV.dev unreachable, the system is not supported, or `--osv-url off`. Earlier findings stay until a lookup works |

After you update the package, the finding goes away at the next check.

## Tested

Rate limiting and the lookup were tested with unit tests, mutation checks and a
live run. A real lookup against OSV.dev was **not** tested yet
([live report](../test-reports/test-report-live-and-end-to-end.md)).
