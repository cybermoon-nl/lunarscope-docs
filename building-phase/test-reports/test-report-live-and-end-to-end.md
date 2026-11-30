# Test report: live and end-to-end tests

**Date:** 2026-11-30
**Covers:** tests done between 2026-10-17 and 2026-11-30 on `lunarscope-modules`, `lunarscope-agent` (0.1.0 to 0.5.2) and `lunarscope-master` (0.1.0 to 0.10.0)
**Author:** documentation task, from the change documents. No new live test was run for this report.

## 1. Scope

Tests that run the real programs, outside the unit tests: real binaries, real
HTTP and TLS, real systemd, real Ubuntu 24.04 containers, a browser, a real
phone. Each line says where the evidence is.

Not in scope: unit tests and mutation checks
([test-report-unit-and-mutation.md](test-report-unit-and-mutation.md)) and the
security analysis ([test-report-security.md](test-report-security.md)).

## 2. Method

The tests were done by Claude for the user, mostly with these rules (from the
documents):

- A **temporary master** on a spare local port (3031, 3041, 3077, 3078, ...)
  with a new database. The development service `lunarscope` on port 3030 and the
  demo containers were not touched.
- **Podman containers** with `ubuntu:24.04` as "servers": clean, or with known
  weaknesses (`scripts/demo-agents.sh`). Containers have no systemd, so a small
  loop stands in for it. Where it mattered, a container **booted with systemd**
  was used.
- **Independent tools** to check results: an independent Python TOTP
  implementation, `zbarimg` for QR codes, `openssl`/`curl` for TLS, `caddy
  validate`, `systemd-analyze`.
- A real browser (the built-in browser pane or headless Chromium) for the
  pages.
- Test keys and passwords were throwaway. Test masters and containers were
  removed afterwards.

## 3. Results

Legend: Pass = worked as expected. Partly = something is not covered.

### 3.1 Whole system

| # | Date | Test | Environment | Result | Source |
|---|------|------|-------------|--------|--------|
| E1 | 2026-11-04 | **End-to-end:** master and agent release builds, agent registers, sends, dashboard shows it. Master stopped for 15 s and started again | Fedora, plain HTTP on 127.0.0.1 | Pass. 12 rows after 4 cycles, 3 current results; agent recovered without restart; open dashboard kept refreshing | [step-33](../phase-3-lunarscope-master/step-33-end-to-end-test.md) |
| E2 | 2026-11-04 | Same, as **systemd services** in an Ubuntu 24.04 container with real `openssh-server`, `ufw`, `apt`. Findings fixed by the admin. Master restarted while the agent ran | Ubuntu 24.04 (systemd) | Pass. Both active, run as `lunarscope`; master 8.8 MB RSS, agent 5.0 MB; 5 real findings; High to Pass after the fix; no result lost in the restart | [step-33](../phase-3-lunarscope-master/step-33-end-to-end-test.md) |
| E3 | 2026-11-04 | **Full re-test** of the tagged releases, clean build, `--locked`; then on Ubuntu 24.04 as an unprivileged user | Fedora and Ubuntu 24.04 | Pass: 219/219. First Ubuntu run 27/33 (agent) and 131/132 (master) because of a missing `ca-certificates` package and a compile-time path; 219/219 after fixing the set-up. One small product finding (unclear error), fixed in agent 0.1.1 | [retest-2026-11-04](../retest-2026-11-04.md), [fix-0.1.1](../phase-2-lunarscope-agent/fix-0.1.1-ca-certificates.md) |
| E4 | 2026-11-24 | **Agent self-update** end to end with a throwaway key: signed 0.5.1 offered, agent downloads, checks, stages, exits 75, installs, restarts as 0.5.1 | Test master 0.7.0 on 3078; container `ls-update-test` | Pass | [test-2026-11-24](../phase-3-lunarscope-master/test-2026-11-24-agent-update-and-mfa.md) |
| E5 | 2026-11-24 | Four **refusal cases** of the update: no signature, older version, other key, binary changed after signing | same | Pass. All four refused as designed | same |
| E6 | 2026-11-24 | **Two-step login** end to end with an independent TOTP: setup, QR (Account page and PDF) decoded with `zbarimg`, login, wrong code, same code twice, recovery key typed in lower case, new setup, old key, `reset-mfa` | same | Pass | same |
| E7 | 2026-11-25 | **Real key and real phone:** release key made, four demo agents updated 0.5.0 to 0.5.1 (one, then all), two-step login with an authenticator app on a real phone | Dev master (service, port 3030), 4 demo containers | Pass | same, section "Follow-up 2026-11-25" |
| E8 | after 2026-11-25 | **Stuck update fix:** a 9.9.9 binary signed with a throwaway key. Agent 0.5.2 reports the failure; old agent 0.5.1 tries once, is shown as stuck, and retries after Try again | Test master 0.10.0 on 3078 | Pass. The page showed "Update failed: ..." and the stuck text, on desktop and at 375 px | [fix-0.10.0](../phase-3-lunarscope-master/fix-0.10.0-stuck-agent-updates.md) |

### 3.2 Modules and agent (phase 1 and 2)

| # | Test | Environment | Result | Source |
|---|------|-------------|--------|--------|
| A1 | `package_scan` against real `apt` output in three situations, run as the unprivileged user | Ubuntu 24.04 container | Pass | [step-07](../phase-1-lunarscope-modules/step-07-package-scan.md) |
| A2 | All modules and the 46 (later 54) tests in three states of the container (bare, with SSH, with UFW) | Ubuntu 24.04 container | Pass | [step-09](../phase-1-lunarscope-modules/step-09-unit-tests.md) |
| A3 | Agent against a fake master written in Python | Fedora | Pass: 200 on every request, age 0 | [step-16](../phase-2-lunarscope-agent/step-16-http-post.md) |
| A4 | **TLS checks:** agent against an HTTPS fake master, three cases | Fedora | Pass: unknown CA refused (`UnknownIssuer`); TLS 1.2 only refused (`ProtocolVersion`); TLS 1.3 with trusted CA accepted (3 of 3) | [step-16 evidence](../phase-2-lunarscope-agent/evidence/step-16-tls-checks.txt) |
| A5 | **Master outage** while the agent loops, and six start-up errors | Fedora | Pass: agent keeps running, recovers without restart, exit code 1 with a clear line for each start-up error | [step-18](../phase-2-lunarscope-agent/step-18-error-handling.md) |
| A6 | **Release size and memory** | Ubuntu 24.04 | Binary 3.2 MB (from 7.5 MB); about 4.5 MB RSS; a cycle takes 1.3 s of which almost all is `apt-get` (peak 103 MB with child) and 9 ms without `package_scan` | [step-19](../phase-2-lunarscope-agent/step-19-release-build.md) |
| A7 | **Real systemd run** of the unit with all hardening, `ufw disable` check, broken config | Ubuntu 24.04 container with systemd | Pass. `systemd-analyze security` 1.2 OK; broken config stops after the start limit. Warning only for `ProtectHostname` (container limit) | [step-20](../phase-2-lunarscope-agent/step-20-systemd-unit.md) |
| A8 | Agent on bare Ubuntu without `ca-certificates` after the fix | Ubuntu 24.04 container | Pass: clear message with a hint | [fix-0.1.1](../phase-2-lunarscope-agent/fix-0.1.1-ca-certificates.md) |
| A9 | Daily scan time: manual run of the schedule | Fedora | Pass. Not tested: a real 24 h wait, the 10 minute re-check after a clock change | [change-0.2.0-daily-scan-time](../phase-2-lunarscope-agent/change-0.2.0-daily-scan-time.md) |
| A10 | `lunarscope_scan` on the dev laptop; agent checks all Pass after install, config/binary/service turn High/Critical/High when loosened | Laptop; container `ls-update-test` | Pass. Two "Low, permission denied" are right for a user that is not `lunarscope` | [change-0.2.0-lunarscope-scan](../phase-1-lunarscope-modules/change-0.2.0-lunarscope-scan.md), [test-2026-11-24](../phase-3-lunarscope-master/test-2026-11-24-agent-update-and-mfa.md) |

### 3.3 Master features (phase 3)

| # | Version | Test | Result | Source |
|---|---------|------|--------|--------|
| M1 | 0.1.0 | Dashboard and detail page opened in a browser (HTML escaping, a `<script>` hostname); htmx refresh without reload, 1,121 byte fragment | Pass | [step-28](../phase-3-lunarscope-master/step-28-tera-templates.md), [step-30](../phase-3-lunarscope-master/step-30-server-detail.md), [step-31](../phase-3-lunarscope-master/step-31-htmx-refresh.md) |
| M2 | 0.1.0 | Release binary: start, GET `/`, htmx served, graceful stop | Pass | [step-32](../phase-3-lunarscope-master/step-32-router-and-server.md) |
| M3 | 0.2.0 | Login: `hash-password`, start with a bad file, nine curl requests (redirects, cookie flags, logout, lockout at the 5th), and a browser run | Pass. Not tested by hand: a session that expires after 12 h (covered by unit tests) | [change-0.2.0-dashboard-login](../phase-3-lunarscope-master/change-0.2.0-dashboard-login.md) |
| M4 | 0.3.0 | Migration 3 on real data; GUI; rule scan; "Add agent"; install in a clean container (second use of the link gives 404); running agent picks up a switched-off scan | Pass | [change-0.3.0](../phase-3-lunarscope-master/change-0.3.0-agent-management.md) |
| M5 | 0.3.0 | Stale findings: after installing SSH, the scan removes the old check | Pass | [fix-0.3.0](../phase-3-lunarscope-master/fix-0.3.0-stale-findings.md) |
| M6 | 0.4.0 | `/healthz`, "Add agent" sent twice, "Scan now", new install link | Pass | [change-0.4.0-scan-now](../phase-3-lunarscope-master/change-0.4.0-scan-now-install-link-health.md) |
| M7 | 0.4.0 | Backup one minute after start, opened with Python `sqlite3` | Pass | [change-0.4.0-history](../phase-3-lunarscope-master/change-0.4.0-history-cleanup-backups.md) |
| M8 | 0.4.0 | Time zone Europe/Amsterdam, scan time 02:00 to 01:00 UTC, audit log in CET | Pass | [change-0.4.0-time-zone](../phase-3-lunarscope-master/change-0.4.0-time-zone-settings.md) |
| M9 | 0.4.0 | Users: viewer gets 403 on settings and scan-all, wrong password gives no cookie, audit lines | Pass. Found: users added before the first start stop the `admin` from being made (works as designed, now documented) | [change-0.4.0-user-accounts](../phase-3-lunarscope-master/change-0.4.0-user-accounts.md) |
| M10 | 0.4.0 | **HTTPS with Caddy** (internal CA): headers, TLS 1.2 refused, `/healthz`, install over HTTPS, agent without root cert refused | Pass. Not done: Caddy on the laptop service; firewall rules; a Let's Encrypt certificate | [change-0.4.0-https-caddy](../phase-3-lunarscope-master/change-0.4.0-https-caddy.md) |
| M11 | 0.4.0 | Update end to end with a test key, plus the attack case (binary signed by another key) | Pass | [change-0.4.0-agent-self-update](../phase-3-lunarscope-master/change-0.4.0-agent-self-update.md) |
| M12 | 0.4.1 | Lockout per address over real HTTP with `X-Forwarded-For` | Pass | [change-0.4.1](../phase-3-lunarscope-master/change-0.4.1-login-limit-per-address.md) |
| M13 | 0.5.0 | Browser checks on the demo: Dutch first, filters, clickable changes, unsaved-warning, switches | Pass. One bug found and fixed (time field showed AM) | [change-0.5.0](../phase-3-lunarscope-master/change-0.5.0-ui-feedback.md) |
| M14 | 0.6.0 | Two-step login with an independent TOTP; same code twice gives 401; test e-mail to a **fake** SMTP server (Dutch text, valid PDF) | Pass. Real SMTP not tested | [change-0.6.0](../phase-3-lunarscope-master/change-0.6.0-mfa-email.md) |
| M15 | 0.6.1 | Recovery key in lower case with spaces; PDF 200 and rendered (QR from the same library) | Pass. QR not scanned at that time (done in E6 and E7) | [change-0.6.1-recovery](../phase-3-lunarscope-master/change-0.6.1-mfa-recovery-key.md) |
| M16 | 0.6.1 | CSRF: tokens on all forms, forged POST gives 403, normal save and logout work | Pass | [change-0.6.1-csrf](../phase-3-lunarscope-master/change-0.6.1-csrf-tokens.md) |
| M17 | 0.7.1 | HTML mail rendered in headless Chromium at 720 px and 375 px, Dutch and English | Pass. Not tried in real mail programs | [change-0.7.1](../phase-3-lunarscope-master/change-0.7.1-html-mail.md) |
| M18 | 0.7.0 / 0.8.0 | SMTP file: the page shows only the sender; start log line; no file gives a notice | Pass. Not tried against a **real SMTP server** (STARTTLS, login) | [change-0.7.0](../phase-3-lunarscope-master/change-0.7.0-smtp-config-file.md), [change-0.8.0](../phase-3-lunarscope-master/change-0.8.0-email-server-only-in-file.md) |
| M19 | 0.9.0 | Report per user: AM/PM list, "every 1st of the month", admin overview | Pass | [change-0.9.0](../phase-3-lunarscope-master/change-0.9.0-email-reports-per-user.md) |
| M21 | 0.11.0 | **Live test 2026-11-30** on a test master at 127.0.0.1:3081: 20 wrong keys give 401, then 429 with `Retry-After: 30` even for the right key; agent downloads: 10 times 200, then 429; `POST /api/inventory` gives 202 and stores 2 packages; with `--osv-url off` the finding `vuln_lookup` (Low) appears | Pass. **A real OSV.dev lookup was not tested** (api.osv.dev was unreachable from the development sandbox) | [change-0.11.0](../phase-3-lunarscope-master/change-0.11.0-rate-limit-and-vulnerabilities.md) |
| M20 | 0.8.0 | Secrets out of git: gitleaks 8.30.1 on a throwaway repo and on the full history of three repos | Pass (see the [security report](test-report-security.md)) | [fix-0.8.0](../phase-3-lunarscope-master/fix-0.8.0-secrets-out-of-git.md) |

### 3.4 The demo environments

| # | Test | Result | Source |
|---|------|--------|--------|
| D1 | **Demo agents** (`scripts/demo-agents.sh`): four containers with known weaknesses. First run 10 min 48 s, later faster. Findings per server matched the table (for example legacy-01: Critical telnetd, High `/etc/shadow` and updates). `--remove` took 9 s | Pass. Four script bugs found and fixed | [demo-agents.md](../phase-3-lunarscope-master/demo-agents.md) |
| D2 | **Demo version** (`lunarscope-demo`): tests and builds of the copy, binaries on Ubuntu 24.04 and Debian 13, banner, per-address lockout | Pass. Debian 12 fails: glibc too old (known, documented) | [demo-version.md](../phase-3-lunarscope-master/demo-version.md) |
| D3 | **Demo server** (public, Hetzner): Update pressed for the agents; an hour later still "requested" | Found a real bug (no retry, no feedback) and a process slip (the demo was not synchronised). Fixed in 0.10.0; re-test E8. The first deployment with `setup-server.sh` and `upload.sh` has no test report of its own | [fix-0.10.0](../phase-3-lunarscope-master/fix-0.10.0-stuck-agent-updates.md), [demo-version.md](../phase-3-lunarscope-master/demo-version.md) |
| D4 | **Dev service** `lunarscope` on 3030: install script and unit | Only `bash -n` and `systemd-analyze verify`. The install itself needs sudo and was done by the user | [dev-service.md](../phase-3-lunarscope-master/dev-service.md) |

## 4. Conclusions

- The full chain works in the real world: install by one command, daily scan,
  results on the dashboard, fixing a finding, update of agents, two-step login,
  HTTPS with TLS 1.3. This was shown on Fedora and on Ubuntu 24.04 (also with
  systemd), with a browser and a real phone.
- Live testing found real problems that unit tests did not: the missing
  `ca-certificates` message, an install link problem with users created before
  the first start, four script bugs in the demo agents, and the silent update
  failure on the demo server. All are fixed.
- Resource use is small: the agent uses about 4.5 MB of memory; the master
  about 9 MB at the time of the first test.
- Everything was tested with a few containers. No test with many servers.

## 5. Open issues

| # | Open point | Where it comes from |
|---|------------|---------------------|
| 1 | **No real SMTP server** was used (STARTTLS, login, a provider that rejects a sender) | [change-0.7.0](../phase-3-lunarscope-master/change-0.7.0-smtp-config-file.md), [test-2026-11-24](../phase-3-lunarscope-master/test-2026-11-24-agent-update-and-mfa.md) |
| 2 | The HTML mail was not tried in **real mail programs** (Outlook, Gmail, Apple Mail) | [change-0.7.1](../phase-3-lunarscope-master/change-0.7.1-html-mail.md) |
| 3 | A **Let's Encrypt certificate** from Caddy on a public name: the Caddy test used an internal CA | [change-0.4.0-https-caddy](../phase-3-lunarscope-master/change-0.4.0-https-caddy.md) |
| 4 | The agent was never run on a **real long-term server** for days (a real 24 h wait is not tested) | [change-0.2.0-daily-scan-time](../phase-2-lunarscope-agent/change-0.2.0-daily-scan-time.md) |
| 5 | **No performance test with many agents.** Only 1 to 4 agents at a time | this report; planned in [test-plan-phase-4.md](test-plan-phase-4.md) |
| 6 | **No usability test with SMBs** yet | planned in [test-plan-phase-4.md](test-plan-phase-4.md) |
| 7 | Other Linux distributions (Debian 12, RHEL family) and non-`apt` systems were not tested. `package_scan` only works with `apt` | [step-07](../phase-1-lunarscope-modules/step-07-package-scan.md), [demo-version.md](../phase-3-lunarscope-master/demo-version.md) |
| 8 | The deployment scripts of the demo (`setup-server.sh`, `upload.sh`) have no written test report | [demo-version.md](../phase-3-lunarscope-master/demo-version.md) |
| 9 | Rate limiting was tested live (M21). The new SQ1 modules ran on the Fedora laptop only, not on a real Ubuntu 24.04 server | [change-0.3.0-sq1-checks](../phase-1-lunarscope-modules/change-0.3.0-sq1-checks.md) |
| 11 | **No real OSV.dev lookup was tested** (the API was unreachable from the sandbox): real CVE answers, the 7-day cache, Ubuntu and Debian release names, and the finding texts with real data | [change-0.11.0](../phase-3-lunarscope-master/change-0.11.0-rate-limit-and-vulnerabilities.md) |
| 10 | The fix document for 0.10.0 (E8) has no date; it comes after 0.9.0 (2026-11-25) | [fix-0.10.0](../phase-3-lunarscope-master/fix-0.10.0-stuck-agent-updates.md) |
