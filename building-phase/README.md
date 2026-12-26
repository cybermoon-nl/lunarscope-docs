# Building phase

Implementation log for the Lunarscope prototype. Every step from the
step-by-step guide gets its own file, describing what was done, why, and how
it was verified.

| Phase | Repo | Steps |
|-------|------|-------|
| 1 | `lunarscope-modules` (shared library) | 1 – 10 |
| 2 | `lunarscope-agent` | 11 – 21 |
| 3 | `lunarscope-master` | 22 – 34 |
| 4 | CI/CD (agent + master) | 35 – 40 |

## Decisions and feedback

- [Decision records (ADR-001 to ADR-011)](decisions/README.md): one record per major decision (Rust, push to the master, SQLite, Tera + HTMX, scan modules and rule scans, channel security, signed updates, OSV lookup on the master, dashboard login, CI and releases, validation of findings), each with the options considered, how they scored (numbers from the research and PoCs), consequences and evidence. ADR-002 (offline status) and ADR-011 (severity check) are accepted and implemented in master 0.12.0.
- [Feedback log](feedback-log.md): all feedback from Marc, Gianni and the portfolio feedback of 2026-12-01, with what was done, the evidence and the status (done, in progress, open).

## Architecture

- [Architecture as built](architecture-as-built.md): the system as built (master 0.6.1, agent 0.4.1) next to the architecture design document, with every difference (D1–D19) and why, the 9-table data model, and four small inconsistencies to fix.
- [Fix 0.6.1 — Caddy proxies to port 3000](phase-3-lunarscope-master/fix-0.6.1-caddy-port.md): the Caddyfile pointed at the dev port 3030 while the service listens on 3000 (502 on a fresh install); a test now keeps them equal.
- [Fix 0.6.1 — Semgrep blocks the build](phase-3-lunarscope-master/fix-0.6.1-semgrep-blocking.md): `|| true` removed in the CI of master, agent and modules; findings 47/18/17 fixed to 0 (pinned actions, Dependabot cooldown, test secrets, one rule excluded).
- [Change 0.6.1 — CSRF tokens](phase-3-lunarscope-master/change-0.6.1-csrf-tokens.md): every dashboard change (24 forms, HTMX, logout) needs a per-session token (hash of the session token); 403 without it, 413 for too big bodies; 10 mutation checks.
- [Fix 0.6.1 — CI on the self-hosted runner, vulnerable dependencies](phase-3-lunarscope-master/fix-0.6.1-ci-runner-and-dependencies.md): Docker and workspace ownership on the runner, gitleaks false positive, `libsqlite3-sys` 0.40 and `url` 2.5.9 (two advisories), token for the private modules repo, `deny.toml` for modules.
- [Change 0.7.0 — SMTP server from a config file](phase-3-lunarscope-master/change-0.7.0-smtp-config-file.md): `--smtp-file /etc/lunarscope/smtp.toml` (mode 640 checked) keeps the SMTP server and password out of the database; the page shows the server read-only; 4 mutation checks (one needed an extra test); not tried on a real SMTP server.
- [Change 0.2.0 — `lunarscope_scan` (modules 0.2.0, master 0.7.0, agent 0.5.0)](phase-1-lunarscope-modules/change-0.2.0-lunarscope-scan.md): Lunarscope checks its own installation (11 checks for agent and master), migration 0010 and EN/NL texts in the master, agent dependency; 9 mutation checks, all caught.
- [Change 0.3.0 — SQ1 checks: `services_scan`, `account_scan`, `file_perms_scan` (modules 0.3.0)](phase-1-lunarscope-modules/change-0.3.0-sq1-checks.md): the remaining SQ1 areas (unnecessary services, account integrity, file permissions; CIS 2.1.x, 5.4.2.1, 7.1.11/13, 7.2.2) as 17 checks, migration 0014 and EN/NL texts in the master, agent unchanged; 21 mutation checks, all caught; SUID baseline still to verify on a real Ubuntu 24.04.
- [Live test 2026-11-24 — agent self-update and two-step login](phase-3-lunarscope-master/test-2026-11-24-agent-update-and-mfa.md): signed update 0.5.0 to 0.5.1 with a throwaway key and four refusal cases; MFA with an independent TOTP and QR scans; real phone and SMTP not tested.
- [Change 0.7.1 — the weekly report as an HTML mail](phase-3-lunarscope-master/change-0.7.1-html-mail.md): verdict box, counts per severity, score per server and "Fix these first" cards with advice; multipart/alternative with the text as fallback, tables and inline styles, no images, everything escaped; 7 mutation checks (one needed an extra test); not tried in real mail programs.
- [Change 0.8.0 — the e-mail server only in the config file](phase-3-lunarscope-master/change-0.8.0-email-server-only-in-file.md): server (host, login, sender) only from `--smtp-file`, the page sets recipients, on/off, day, time and language and shows only the sender address; migration 0011 deletes server settings from the database; fixes the language radio that showed the dashboard language; 6 mutation checks (two needed an extra assertion or test).
- [Fix 0.8.0 — secrets can't end up in git](phase-3-lunarscope-master/fix-0.8.0-secrets-out-of-git.md): `.gitignore` for `smtp.toml`, keys and tokens in every repo, gitleaks rules in CI (also `git add -f` and filled-in copies), the demo sync skips them.
- [Change 0.9.0 — the e-mail report per user](phase-3-lunarscope-master/change-0.9.0-email-reports-per-user.md): every user sets their own report on the Account page (table `email_reports`, migration 0012 gives the shared report to the first admin), times follow the time format of Settings → General, new option "every 1st of the month", admin overview of all reports; 8 mutation checks (one needed an extra test).
- [Fix 0.10.0 — an agent update that stays on "requested" (agent 0.5.2), and tables on phones](phase-3-lunarscope-master/fix-0.10.0-stuck-agent-updates.md): the demo had not been synchronised (0.5.1 signed again); a failed update stayed silent and was never retried. Now the agent reports why (`POST /api/update-failed`) and retries after 10 min, pressing Update again gives the agent a new configuration so older agents try again too, and the page shows "Update failed: …" or "stuck" with a Try again button; every table becomes cards on phones; 9 mutation checks, all caught.
- [Change 0.11.0 — rate limiting, known vulnerabilities via OSV.dev (NVD), modules in the master repo (agent 0.6.0, modules 0.3.0)](phase-3-lunarscope-master/change-0.11.0-rate-limit-and-vulnerabilities.md): token buckets per agent, per address for wrong keys and for downloads (429 + Retry-After); the agent sends its source packages, only the master asks OSV.dev, findings per package with CVE ids and the fixed version; modules crate moved to `lunarscope-master/modules`; CI images pinned, Dependabot majors applied; 12 mutation checks (one needed reordered test data); a real OSV.dev lookup is still open.
- [Fix 0.11.0 — CI hung on the cache upload, agent CI got 403](phase-3-lunarscope-master/fix-0.11.0-ci-cache-and-modules-token.md): `actions/cache` v6 hung uploading ~1 GB from the self-hosted runner, replaced by a persistent `CARGO_TARGET_DIR` per job; `timeout-minutes: 30` on every job; `MODULES_READ_TOKEN` needs read access to `lunarscope-master`.
- [Change 0.12.0 — mentor feedback: offline status, resending, severity checks (agent 0.6.1, modules 0.4.0)](phase-3-lunarscope-master/change-0.12.0-mentor-feedback-offline-resend-severity.md): a server is offline after 5 minutes without contact; the agent sends again after 5 minutes when the master was unreachable (nothing stacked); the master refuses a severity that doesn't fit the check (expected severities per check from the modules crate, rule definitions); live tested; 12 mutation checks (one needed a test fix).
- [Fix 0.12.0 — findings from the documentation review](phase-3-lunarscope-master/fix-0.12.0-review-findings.md): `update-sign` signs the binary's own version (it could sign a wrong one); 502/503/504/429 from Caddy count as "master unreachable" so the agent resends after 5 minutes; route table, stale comments and the master README brought up to date; 2 mutation checks, both caught.
- [Change 0.13.0 — one-command onboarding and a separate master per client](phase-3-lunarscope-master/change-0.13.0-onboarding-and-client-instance.md): `curl -fsSL https://<master>/onboard | sudo bash` registers a server (hostname, OS, kernel, addresses, public IP as the master sees it) and installs the agent; the server waits for an admin's approval (403 until then, separate table, rate limit 5/hour per address, max 25 waiting); `install/setup-client.sh` gives each client its own master with a Linux user, a systemd slice (Softlapp: 200 MB, 25% CPU) and a 2 GB disk image; Softlapp live on softlapp.lunarscope.nl; 9 tests, 6 mutation checks caught, tested end to end locally and live.

## Re-checks

- [2026-11-04 — date check and full re-test](retest-2026-11-04.md): 219/219 tests pass on Fedora and Ubuntu 24.04; one small agent finding (unclear error without `ca-certificates`).
- [Agent v0.1.1 — clear error without `ca-certificates`](phase-2-lunarscope-agent/fix-0.1.1-ca-certificates.md): fix for the re-test finding; own error kind, full error chain and a hint.
- [Agent v0.2.0 — daily scan at a fixed time](phase-2-lunarscope-agent/change-0.2.0-daily-scan-time.md): `scan_time = "02:00"` (UTC) replaces `interval_seconds`; the master's stale limit goes from 2 h to 25 h (released in master v0.2.0).
- [Master v0.2.0 — login for the dashboard](phase-3-lunarscope-master/change-0.2.0-dashboard-login.md): the dashboard pages need a password (Argon2 hash in `--password-file`, made with `lunarscope-master hash-password`); sessions, logout, lockout after 5 wrong passwords.
- [Fix agent 0.5.0 — flaky sender test](phase-2-lunarscope-agent/fix-0.5.0-flaky-sender-test.md): the fake master answered before handing the request to the test, so a busy CI runner saw 1 request instead of 2; it now hands it over first.
- [Agent code overview](phase-2-lunarscope-agent/code-overview.md): what each file and function of the agent does (v0.4.0).
- [Agent + master v0.3.0 — new GUI, agent management, rule scans](phase-3-lunarscope-master/change-0.3.0-agent-management.md): reference design with EN/NL, switch scans per agent and set the scan time without reinstalling, one-time install command from "Add agent", rule scans (TOML) sent to the agents, Report page.
- [Fix 0.3.0 — fixed problems no longer stay on the dashboard](phase-3-lunarscope-master/fix-0.3.0-stale-findings.md): after a complete scan the agent sends `POST /api/scan-complete`; the master removes checks that weren't reported any more.
- [Development service `lunarscope`](phase-3-lunarscope-master/dev-service.md): run the master as a systemd service on the dev laptop; `sudo systemctl restart lunarscope` picks up the newest builds.
- [Demo agents in containers](phase-3-lunarscope-master/demo-agents.md): `scripts/demo-agents.sh` starts four Ubuntu containers with known weaknesses and installs the agent on them through "Add agent".
- [0.4.0 — Scan now, new install link, `/healthz`, no double agents](phase-3-lunarscope-master/change-0.4.0-scan-now-install-link-health.md)
- [0.4.0 — history cleanup and daily backups](phase-3-lunarscope-master/change-0.4.0-history-cleanup-backups.md): `--keep-days` (90), `--backups` (7), `VACUUM INTO` while running.
- [0.4.0 — time zone in a Settings page](phase-3-lunarscope-master/change-0.4.0-time-zone-settings.md): times shown in the chosen zone; scan times are local and sent to agents as UTC (summer/winter time handled).
- [0.4.0 — user accounts, read-only role, audit log](phase-3-lunarscope-master/change-0.4.0-user-accounts.md): log in with a user name; `admin` is made from the old dashboard password.
- [0.4.0 — signed agent self-update](phase-3-lunarscope-master/change-0.4.0-agent-self-update.md): Update buttons; releases signed offline with a key the master never has.
- [0.4.0 — HTTPS with Caddy](phase-3-lunarscope-master/change-0.4.0-https-caddy.md): `install/Caddyfile`, TLS 1.3, security headers.
- [0.4.0 — CI, `deny.toml`, dependency security updates](phase-3-lunarscope-master/change-0.4.0-ci-and-dependencies.md): rustls, webpki, ctutils updated; one SQLite advisory ignored with a reason.
- [0.4.1 — login lockout per address](phase-3-lunarscope-master/change-0.4.1-login-limit-per-address.md): 5 wrong passwords lock only that address (behind Caddy: from `X-Forwarded-For`), 100 in total lock everyone.
- [Demo version (`lunarscope-demo`)](phase-3-lunarscope-master/demo-version.md): separate copy of master and agent with a demo banner and a Hetzner deploy kit, for showing it to companies.
- [0.5.0 — UI feedback](phase-3-lunarscope-master/change-0.5.0-ui-feedback.md): Servers tab, last + previous scan, Change scans page with confirmation, dashboard filters, clickable new findings, 24h/AM-PM setting, Dutch by default.
- [Master code overview](phase-3-lunarscope-master/code-overview.md): what each file, table, route and function of the master does (v0.4.0).

## User guide

Written 2026-11-30 for master 0.11.0 and agent 0.6.0. For the administrator
(install, add a server, signed updates, rule scans) and for the daily user
(login, two-step login, dashboard, fixing, reports).

- [User guide index](user-guide/README.md): the list of all guides.
- [Administrator: install the master](user-guide/admin-1-install-master.md): systemd, Caddy and HTTPS, password file, `smtp.toml` (mode 640), backups, `add-user`, `reset-mfa`.
- [Administrator: add a server](user-guide/admin-2-add-server.md): "Add server" and the one-time install command.
- [Administrator: signed agent updates](user-guide/admin-3-agent-updates.md): `update-keygen`, `update-sign`, Update / Update all, "Update failed", "stuck", Try again.
- [Administrator: rule scans](user-guide/admin-4-rule-scans.md) and [new in master 0.11.0](user-guide/admin-5-new-in-0.11.0.md) (rate limiting and `vuln_scan`).
- [Daily user guides](user-guide/README.md#for-the-daily-user-owner-or-manager-no-it-knowledge-needed): login and recovery key, dashboard, fixing a finding, reports and the e-mail report, account and roles.

## Test reports

Written 2026-11-30. Each report has date, scope, method, results table,
conclusions and open issues.

- [Test reports index](test-reports/README.md)
- [Automated tests and mutation checks](test-reports/test-report-unit-and-mutation.md): 604 tests (master 403, modules 121, agent 80); 367 mutations, 347 caught at once, 18 after one extra test, 2 not caught by a test.
- [Live and end-to-end tests](test-reports/test-report-live-and-end-to-end.md): the re-test, the live tests on Ubuntu 24.04, the update and two-step-login test, and the demo.
- [Security measures and how they were tested](test-reports/test-report-security.md): CSRF, MFA, Argon2id, signed updates, TLS 1.3, secrets out of git, scanners in CI, `lunarscope_scan`; open points.
- [Test plan phase 4](test-reports/test-plan-phase-4.md): templates for the performance, security and usability tests (SMBs, week 18); results still empty.

## Progress

### Phase 1 — `lunarscope-modules`

| Step | Description | Status | Log |
|------|-------------|--------|-----|
| 1 | Repo + crate setup (`lunarscope-modules`) | Done | [step-01](phase-1-lunarscope-modules/step-01-crate-setup.md) |
| 2 | `Severity` enum | Done | [step-02](phase-1-lunarscope-modules/step-02-severity-enum.md) |
| 3 | `Finding` struct | Done | [step-03](phase-1-lunarscope-modules/step-03-finding-struct.md) |
| 4 | `ScanModule` trait | Done | [step-04](phase-1-lunarscope-modules/step-04-scanmodule-trait.md) |
| 5 | `ssh_scan` module | Done | [step-05](phase-1-lunarscope-modules/step-05-ssh-scan.md) |
| 6 | `firewall_scan` module | Done | [step-06](phase-1-lunarscope-modules/step-06-firewall-scan.md) |
| 7 | `package_scan` module | Done | [step-07](phase-1-lunarscope-modules/step-07-package-scan.md) |
| 8 | `mod.rs` + public exports | Done | [step-08](phase-1-lunarscope-modules/step-08-mod-exports.md) |
| 9 | Unit tests per module | Done | [step-09](phase-1-lunarscope-modules/step-09-unit-tests.md), [testing](phase-1-lunarscope-modules/testing.md) |
| 10 | `cargo test` green + tag v0.1.0 | Done — tagged `v0.1.0` on 2026-10-17 | [step-10](phase-1-lunarscope-modules/step-10-release-v0.1.0.md) |

### Phase 2 — `lunarscope-agent`

| Step | Description | Status | Log |
|------|-------------|--------|-----|
| 11 | Repo + binary crate | Done | [step-11](phase-2-lunarscope-agent/step-11-crate-setup.md) |
| 12 | `Config` struct + loading | Done | [step-12](phase-2-lunarscope-agent/step-12-config.md) |
| 13 | Example `config.toml` | Done | [step-13](phase-2-lunarscope-agent/step-13-config-toml.md) |
| 14 | Module registry | Done | [step-14](phase-2-lunarscope-agent/step-14-module-registry.md) |
| 15 | Scan loop | Done | [step-15](phase-2-lunarscope-agent/step-15-scan-loop.md) |
| 16 | HTTP POST to master | Done | [step-16](phase-2-lunarscope-agent/step-16-http-post.md) |
| 17 | Interval timer | Done | [step-17](phase-2-lunarscope-agent/step-17-interval-timer.md) |
| 18 | Error handling | Done | [step-18](phase-2-lunarscope-agent/step-18-error-handling.md) |
| 19 | Release binary + size/memory | Done | [step-19](phase-2-lunarscope-agent/step-19-release-build.md) |
| 20 | systemd unit file | Done | [step-20](phase-2-lunarscope-agent/step-20-systemd-unit.md) |
| 21 | `cargo test` green + tag v0.1.0 | Done — tagged `v0.1.0` on 2026-11-04 | [step-21](phase-2-lunarscope-agent/step-21-release-v0.1.0.md), [testing](phase-2-lunarscope-agent/testing.md) |

### Phase 3 — `lunarscope-master`

| Step | Description | Status | Log |
|------|-------------|--------|-----|
| 22 | Repo + binary crate | Done | [step-22](phase-3-lunarscope-master/step-22-crate-setup.md) |
| 23 | Database setup (migrations) | Done | [step-23](phase-3-lunarscope-master/step-23-database-setup.md) |
| 24 | Database connection (`init_db`) | Done | [step-24](phase-3-lunarscope-master/step-24-database-connection.md) |
| 25 | `POST /api/scan-result` | Done | [step-25](phase-3-lunarscope-master/step-25-api-scan-result.md) |
| 26 | API key validation as separate function | Done | [step-26](phase-3-lunarscope-master/step-26-api-key-validation.md) |
| 27 | `POST /api/register-agent` | Done | [step-27](phase-3-lunarscope-master/step-27-register-agent.md) |
| 28 | Tera templates | Done | [step-28](phase-3-lunarscope-master/step-28-tera-templates.md) |
| 29 | Dashboard `GET /` | Done | [step-29](phase-3-lunarscope-master/step-29-dashboard-route.md) |
| 30 | Server detail `GET /server/{agent_id}` | Done | [step-30](phase-3-lunarscope-master/step-30-server-detail.md) |
| 31 | HTMX refresh | Done | [step-31](phase-3-lunarscope-master/step-31-htmx-refresh.md) |
| 32 | Axum router + serve | Done | [step-32](phase-3-lunarscope-master/step-32-router-and-server.md) |
| 33 | End-to-end test | Done | [step-33](phase-3-lunarscope-master/step-33-end-to-end-test.md) |
| 34 | `cargo test` green + tag v0.1.0 | Done — tagged `v0.1.0` on 2026-11-04 | [step-34](phase-3-lunarscope-master/step-34-release-v0.1.0.md) |
