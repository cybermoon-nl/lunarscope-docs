# Test report: security measures and how they were tested

**Date:** 2026-11-30
**Covers:** `lunarscope-master` 0.11.0, `lunarscope-agent` 0.6.0, `lunarscope-modules` 0.3.0
**Author:** documentation task, from the code and the change documents. No new security test was run for this report. The independent security test is planned in [test-plan-phase-4.md](test-plan-phase-4.md).

## 1. Scope

What security measures exist in Lunarscope, how each one was tested so far, and
what is still open. Lunarscope has an unusual risk: the agents run on the
customer's servers, so a hacked master must not mean hacked servers.

Threats considered, as in the design documents:

| Threat | Main measures |
|--------|---------------|
| Someone guesses or steals a dashboard login | Argon2id, lockout, two-step login, recovery key, sessions |
| A web page tricks a logged-in user into a change | CSRF token, `SameSite=Strict` |
| Someone fakes results from a server, or reads them | API key per agent, timestamp window, TLS 1.3 |
| The master (or the network) is used to run code on servers | Signed updates with an offline key, rules without commands |
| Secrets leak | Secrets out of git, file modes, gitleaks |
| A dependency has a known flaw | cargo audit, cargo deny, semgrep, pinned actions |
| Lunarscope itself is installed unsafely | Self-check module `lunarscope_scan`, systemd hardening |

## 2. Method

Evidence comes from three levels. Each measure below says which were used:

- **U:** unit and route tests in the suite ([report](test-report-unit-and-mutation.md)).
- **M:** mutation check: the control was broken on purpose and the tests failed.
- **L:** live test with the real programs ([report](test-report-live-and-end-to-end.md)).
- **CI:** an automated scanner in the build pipeline.

No penetration test and no external review has been done yet.

## 3. Results

### 3.1 Measures and how they were tested

| # | Measure | What it does | Tested by | Source |
|---|---------|--------------|-----------|--------|
| S1 | **Passwords with Argon2id** | Dashboard passwords stored as an Argon2id hash (`m=19456, t=2, p=1`, random salt). At least 12 characters. A plain password in the password file stops the start. Only one Argon2 check runs at a time, so a burst of logins cannot use all memory | U, M (12 mutations), L (hash and start-up cases with curl) | [change-0.2.0-dashboard-login](../phase-3-lunarscope-master/change-0.2.0-dashboard-login.md) |
| S2 | **Login lockout** | 5 wrong passwords per address per minute give 429. 100 over all addresses lock everyone. The address comes from the connection, and from the last `X-Forwarded-For` only when the connection is from the machine itself | U, M (4), L (real HTTP with the header) | [change-0.4.1](../phase-3-lunarscope-master/change-0.4.1-login-limit-per-address.md) |
| S3 | **Sessions and cookie** | `HttpOnly; Secure; SameSite=Strict`, 12 hours, logout clears it, a deleted user is logged out at once | U, M, L (curl run, browser) | [change-0.2.0](../phase-3-lunarscope-master/change-0.2.0-dashboard-login.md), [change-0.4.0-user-accounts](../phase-3-lunarscope-master/change-0.4.0-user-accounts.md) |
| S4 | **Roles** | Admin and read-only. Read-only gets 403 on settings, scan-all, updates and every change | U, M, L (403 on three routes) | [change-0.4.0-user-accounts](../phase-3-lunarscope-master/change-0.4.0-user-accounts.md) |
| S5 | **Activity (audit) log** | Every change and login writes who did what. Also `reset-mfa` from the command line | U, L | [change-0.4.0-user-accounts](../phase-3-lunarscope-master/change-0.4.0-user-accounts.md), [test-2026-11-24](../phase-3-lunarscope-master/test-2026-11-24-agent-update-and-mfa.md) |
| S6 | **CSRF protection** | Every change (24 forms, HTMX, logout) needs a token derived from the session. 403 without it, 413 for a too big body. The token is not the hash the sessions are stored under | U, M (10, one needed an extra test), L (forged `fetch` gives 403) | [change-0.6.1-csrf-tokens](../phase-3-lunarscope-master/change-0.6.1-csrf-tokens.md) |
| S7 | **Two-step login (TOTP)** | RFC 6238: SHA-1, 6 digits, 30 s, plus or minus one step. Each code works once. 5 wrong codes end the login. Can be required for everyone | U (RFC test vectors), M (17), L (independent Python TOTP; real phone) | [change-0.6.0](../phase-3-lunarscope-master/change-0.6.0-mfa-email.md), [test-2026-11-24](../phase-3-lunarscope-master/test-2026-11-24-agent-update-and-mfa.md) |
| S8 | **Recovery key** | The TOTP secret doubles as the recovery key (PDF, with QR for a new phone). Log in with it turns two-step off and makes the old key useless. The PDF needs a code, except for 10 minutes after turning on. Counted in the lockout | U, M (11 applied, one needed an extra test), L (lower case with spaces; QR scanned) | [change-0.6.1-recovery](../phase-3-lunarscope-master/change-0.6.1-mfa-recovery-key.md) |
| S9 | **API key per agent** | 256-bit random key, stored as SHA-256. `Authorization: Bearer`. A key only works for its own `agent_id`. Authentication is checked before the body. A removed or reconnected agent's key stops working | U, M (about 20 across steps 25 to 27) | [step-25](../phase-3-lunarscope-master/step-25-api-scan-result.md), [step-26](../phase-3-lunarscope-master/step-26-api-key-validation.md), [step-27](../phase-3-lunarscope-master/step-27-register-agent.md) |
| S10 | **Replay protection and body limit** | A timestamp within 60 s each way. Bodies over 64 KiB give 413 | U, M |
| S10b | **Rate limiting (0.11.0)** | Per agent: burst 1000, 5 per second. Failed API keys or admin tokens per address: 20 per 10 minutes, then 429 even with the right key (`Retry-After`). Agent downloads per address: 10, then 1 per minute. In memory | U, M (R1 to R5, all caught), L (2026-11-30) | [change-0.11.0](../phase-3-lunarscope-master/change-0.11.0-rate-limit-and-vulnerabilities.md) | [step-25](../phase-3-lunarscope-master/step-25-api-scan-result.md) |
| S11 | **Admin token** | At least 64 characters, compared in constant time, separate from agent keys. Registration is off without it | U, M | [step-27](../phase-3-lunarscope-master/step-27-register-agent.md) |
| S12 | **TLS 1.3 only** | Caddy accepts only TLS 1.3 and adds HSTS, `X-Frame-Options: DENY`, `nosniff`, `Referrer-Policy`, no `Server` header. The agent verifies the certificate with the system store, never falls back, and accepts plain `http://` only for localhost | L (agent: unknown CA refused, TLS 1.2 refused, TLS 1.3 accepted; Caddy: headers, TLS 1.2 refused), `caddy validate` | [step-16 evidence](../phase-2-lunarscope-agent/evidence/step-16-tls-checks.txt), [change-0.4.0-https-caddy](../phase-3-lunarscope-master/change-0.4.0-https-caddy.md) |
| S13 | **Signed agent updates** | Ed25519, private key offline. The signature covers version and SHA-256. Only newer versions. Size limit 64 MiB. Checked by the agent and again as root before install. The master cannot choose what is installed | U (13 tests), M (16, two needed an extra test), L (end to end; four refusal cases; attack with another key; real release key) | [change-0.4.0-agent-self-update](../phase-3-lunarscope-master/change-0.4.0-agent-self-update.md), [test-2026-11-24](../phase-3-lunarscope-master/test-2026-11-24-agent-update-and-mfa.md) |
| S14 | **Rule scans cannot run code** | Fixed test types, no command. Option-like names, relative and `..` paths are refused | U, M (5 agent and several master mutations) | [change-0.3.0](../phase-3-lunarscope-master/change-0.3.0-agent-management.md) |
| S15 | **Output escaping** | Tera autoescape on. Agent data (even a `<script>` hostname) is escaped. HTML mail escapes everything | U, M (several), L (browser) | [step-28](../phase-3-lunarscope-master/step-28-tera-templates.md), [change-0.7.1](../phase-3-lunarscope-master/change-0.7.1-html-mail.md) |
| S16 | **Install script** | One-time link (hash stored, 1 hour). The agent is checked by SHA-256. The link is not valid twice. Agent config is `root:lunarscope`, 640 | U, M, L (second use gives 404) | [change-0.3.0](../phase-3-lunarscope-master/change-0.3.0-agent-management.md) |
| S17 | **Secrets out of git** | `.gitignore` for `smtp.toml`, tokens, password file, update-signing key, in every repo. gitleaks custom rules also catch `git add -f` and filled-in copies. The SMTP file must be mode 640 or the master refuses to start. The SMTP server and password are never in the database | U (permission check), M (one), L (gitleaks on a throwaway repo and on the full history of three repos: no leaks) | [fix-0.8.0](../phase-3-lunarscope-master/fix-0.8.0-secrets-out-of-git.md), [change-0.7.0](../phase-3-lunarscope-master/change-0.7.0-smtp-config-file.md), [change-0.8.0](../phase-3-lunarscope-master/change-0.8.0-email-server-only-in-file.md) |
| S18 | **systemd hardening** | Agent and master run as the user `lunarscope` with `NoNewPrivileges`, `ProtectSystem=strict`, system call filter, no capabilities and more | L (`systemd-analyze security` 1.2 OK for the unit; real systemd run in a container; the one warning is a container limit) | [step-20](../phase-2-lunarscope-agent/step-20-systemd-unit.md), [step-33](../phase-3-lunarscope-master/step-33-end-to-end-test.md) |
| S19 | **Self-check module `lunarscope_scan`** | Lunarscope checks its own installation. 6 agent checks (settings file private, settings protected against changes, results sent over https, own key, binary not writable, service not running as root) and 5 master checks (binary, listens on localhost only, https proxy, secrets private, data private). A loose install gives High or Critical | U (12 tests), M (9, all caught), L (all 6 agent checks Pass after install; High, Critical, High after loosening; master checks on the laptop) | [change-0.2.0-lunarscope-scan](../phase-1-lunarscope-modules/change-0.2.0-lunarscope-scan.md), [test-2026-11-24](../phase-3-lunarscope-master/test-2026-11-24-agent-update-and-mfa.md) |
| S20 | **Agent runs only read-only actions** | The agent reads files and runs `systemctl is-active` and `apt-get -s`. Outbound HTTPS only. A panicking module becomes a finding, the others run | U, M, L (inside the sandbox) | [step-15](../phase-2-lunarscope-agent/step-15-scan-loop.md), [step-20](../phase-2-lunarscope-agent/step-20-systemd-unit.md) |

### 3.2 Automated scanners in CI (build pipeline)

All run on every push and pull request. Semgrep and gitleaks block the build.

| Scanner | What it checks | Status | Source |
|---------|----------------|--------|--------|
| **gitleaks** | Secrets in the full git history, with extra Lunarscope rules | 0 leaks in master, agent and modules. One false positive (the public RFC 6238 test key in a test) was removed from the code | [fix-0.6.1-ci-runner](../phase-3-lunarscope-master/fix-0.6.1-ci-runner-and-dependencies.md), [fix-0.8.0](../phase-3-lunarscope-master/fix-0.8.0-secrets-out-of-git.md) |
| **semgrep** | Code patterns (`--config=auto --error`). `\|\| true` was removed so it blocks | 47, 18, 17 findings fixed to 0. One rule is excluded (the Django CSRF rule, which does not fit Tera templates; the real protection is S6) | [fix-0.6.1-semgrep-blocking](../phase-3-lunarscope-master/fix-0.6.1-semgrep-blocking.md) |
| **cargo audit** | Known advisories (RustSec) in dependencies | In CI. Advisories found and fixed: rustls (4), rustls-webpki, webpki-root-certs, ctutils, libsqlite3-sys (SQLite CVE), `url` | [change-0.4.0-ci](../phase-3-lunarscope-master/change-0.4.0-ci-and-dependencies.md), [fix-0.6.1-ci-runner](../phase-3-lunarscope-master/fix-0.6.1-ci-runner-and-dependencies.md) |
| **cargo deny** | Advisories, licenses, duplicate crates, sources. `deny.toml` in all three repos | Passed locally (cargo-deny 0.21.0) for master and agent in 0.4.0, and in CI. Not run locally for the 0.6.1 fixes | same |
| **clippy `-D warnings`, `cargo fmt`** | Code quality | Clean | [fix-0.10.0](../phase-3-lunarscope-master/fix-0.10.0-stuck-agent-updates.md) |
| **Pinned actions and Dependabot cooldown** | Supply chain of the pipeline: actions pinned to commit SHAs, Dependabot waits 7 days for new releases | Done in all three repos | [fix-0.6.1-semgrep-blocking](../phase-3-lunarscope-master/fix-0.6.1-semgrep-blocking.md) |
| **`--locked` builds** | The build uses exactly `Cargo.lock` | Done | [change-0.4.0-ci](../phase-3-lunarscope-master/change-0.4.0-ci-and-dependencies.md) |

### 3.3 Mutation checks on security controls

The mutation checks of the controls above, in numbers (from the
[unit and mutation report](test-report-unit-and-mutation.md)): login 12, per-address
lockout 4, user accounts 7, MFA 17, recovery key 11, CSRF 10, signed update 16,
API key and admin token (steps 25 to 27) 20, stale findings 9, SMTP file 4, `lunarscope_scan` 9. Every
one was caught after at most one extra test. That includes the cases where a
control is **removed** (for example "skip the signature check", "skip the CSRF
check", "accept any API key").

## 4. Conclusions

- The main design decision holds in tests: the master cannot make agents run
  other code. The update is signed with a key it does not have, and the attack
  case (signed with another key) was refused.
- Every login route has several layers: password, lockout, optional second
  step, recovery key, CSRF token, secure cookie. They were tested one by one and
  in the browser.
- Secrets are kept out of git by three layers, and the history of all repos is
  clean.
- Dependencies are scanned automatically, and several real advisories were found
  and fixed by the scanners.
- The tests so far are made by the builders. They show that the controls work as
  designed. They do not show that nothing was missed.

## 5. Open issues

| # | Open point | Notes | Source |
|---|------------|-------|--------|
| 1 | **Rate limiting on the agent API is built (0.11.0) but only tested by us**: unit tests, 5 mutations, one live run (20 wrong keys, then 429). It is in memory, so it resets at a restart. An independent test is still to do | [architecture-as-built](../architecture-as-built.md), section 8, item 3 |
| 2 | **No independent security test** (penetration test, web scan, review by someone else) | Planned in phase 4 | [test-plan-phase-4.md](test-plan-phase-4.md) |
| 3 | **TOTP secret is stored as is** in the database (needed to compute codes) and is also the recovery key. Anyone with the database can generate codes | Accepted design choice. Option: encrypt it with a key outside the database | [architecture-as-built](../architecture-as-built.md), section 4 |
| 4 | **Update key loss or theft** needs a reinstall of every agent. There is no revocation | Documented limit | [change-0.4.0-agent-self-update](../phase-3-lunarscope-master/change-0.4.0-agent-self-update.md) |
| 5 | **`curl ... \| sudo bash`** install. The link is secret and one-time, and the HTTPS certificate protects it, but a stolen link in its first hour gives an attacker a registered agent | Accepted. The link works once | [change-0.3.0](../phase-3-lunarscope-master/change-0.3.0-agent-management.md) |
| 6 | **Internal CA** option needs the root certificate trusted on every agent machine and browser | Operational risk | [change-0.4.0-https-caddy](../phase-3-lunarscope-master/change-0.4.0-https-caddy.md) |
| 7 | **`cargo audit` and `cargo deny` were not run locally** in the 0.6.1 CI fixes (tools not installed), only in CI | Run once locally before the final hand-in | [fix-0.6.1-ci-runner](../phase-3-lunarscope-master/fix-0.6.1-ci-runner-and-dependencies.md) |
| 8 | Advisory ignores: none are left. `deny.toml` in the master has `ignore = []` (checked 2026-11-30). The 0.4.0 SQLite ignore was removed in 0.6.1 by updating | Keep it that way: every new ignore needs a reason | [fix-0.6.1-ci-runner](../phase-3-lunarscope-master/fix-0.6.1-ci-runner-and-dependencies.md) |
| 9 | **Semgrep excludes one rule** (Django CSRF) because the templates use Tera. If a new form is added without the hidden token, semgrep will not warn. A test (`every_form_on_the_pages_carries_the_csrf_token_of_the_session`) does | Keep that test | [fix-0.6.1-semgrep-blocking](../phase-3-lunarscope-master/fix-0.6.1-semgrep-blocking.md) |
| 10 | Behind a proxy the address for lockout comes from `X-Forwarded-For` only when the peer is on the same machine. A different proxy set-up would need a change | Documented | [change-0.4.1](../phase-3-lunarscope-master/change-0.4.1-login-limit-per-address.md) |
| 11 | **`vuln_scan` has no independent security analysis yet.** The master contacts OSV.dev (only names, versions and the release are sent, never host names; answers cached 7 days; one lookup at a time; can be turned off with `--osv-url off`). A real OSV.dev answer was never tested | Test timeouts, odd answers, huge package lists, and SSRF in the plan | [change-0.11.0](../phase-3-lunarscope-master/change-0.11.0-rate-limit-and-vulnerabilities.md) |
| 12 | Real SMTP over STARTTLS and login was never tried | See the live report | [test-report-live-and-end-to-end.md](test-report-live-and-end-to-end.md) |
| 13 | The agent reads many files as an unprivileged user, so some checks are "Low, permission denied". That is safe, but the report can look incomplete | Documented | [change-0.2.0-lunarscope-scan](../phase-1-lunarscope-modules/change-0.2.0-lunarscope-scan.md) |
