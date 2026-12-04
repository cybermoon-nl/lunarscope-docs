# ADR-009: Dashboard login with Argon2id, optional two-step login (TOTP) and CSRF tokens

**Status:** Accepted. Login with password: 2026-11-16 (master 0.2.0). User accounts and roles: 2026-11-16 (0.4.0). Lockout per address: 2026-11-17 (0.4.1). Two-step login and recovery key: 2026-11-23 (0.6.0, 0.6.1). CSRF tokens: 2026-11-23 (0.6.1).
The design document had a dashboard without login ("internal network"); this decision replaces that (D11 in [architecture-as-built.md](../architecture-as-built.md)). The project plan lists "dashboard login with MFA" as in scope.

## Context

The dashboard shows which servers allow root login over SSH, have no firewall
or miss security updates. For an attacker it is a list of where to start. The
master must be reachable from the internet, because agents connect to it, so
the dashboard is on the internet too. Requirements:

- Only named users, with a view-only role for people who just need to read.
- Resistant to guessing and to a stolen database.
- Works for non-technical users: no extra hardware, a recovery path when a phone is lost.
- A web page elsewhere must not be able to make a logged-in admin change things.

## Options considered

Where and how to log in:

| Option | Pros | Cons |
|--------|------|------|
| **Login in the master with its own users (chosen)** | Part of the tested code; works with any proxy; roles and audit log per user | We own the password and session code |
| Basic authentication in the reverse proxy (Caddy) | Few lines | One shared secret, no roles, no per-user audit, no second step, no lockout rules of our own; protection not part of the master's tests |
| No login, internal network only (the design document) | Simplest | Not true in practice: the master is on the internet because agents reach it |
| Log in with the admin token (the curl secret) | One secret | Mixes the machine secret and the human password; rejected in [change 0.2.0](../phase-3-lunarscope-master/change-0.2.0-dashboard-login.md) |
| External single sign-on (OIDC) | Central accounts | Another service for an SMB to run or buy; not in the sources, reasoning only |

How passwords are stored:

| Option | Pros | Cons |
|--------|------|------|
| **Argon2id** (`m=19456 KiB, t=2, p=1`, random salt, at least 12 characters) | Current OWASP recommendation, slow for guessers; passwords are guessable, unlike 256-bit API keys ([ADR-006](006-agent-master-channel-security.md)) | Uses memory per login; one check at a time so a burst cannot use all memory |
| bcrypt | Widely used | Argon2id is the current recommendation; no reason to prefer it |
| SHA-256 (as for API keys) | Fast | Wrong for human passwords |

Second step:

| Option | Pros | Cons |
|--------|------|------|
| **TOTP (RFC 6238), optional per user, can be required for everyone** | Works with any authenticator app, no extra service or hardware, tested with an independent implementation and a real phone | A phishing site can relay a code; the secret is stored in the database and is also the recovery key |
| Codes by e-mail | No app | Depends on the SMTP set-up and the mailbox being safe; slower |
| WebAuthn / hardware keys | Phishing resistant | Hardware or platform support needed; more code. Not evaluated in the sources; reasoning only |

Recovery when the phone is lost: the TOTP secret is also the recovery key (the
user's choice, [change 0.6.1](../phase-3-lunarscope-master/change-0.6.1-mfa-recovery-key.md)),
as a printable PDF with a QR code; an admin can reset it (`Settings, Users`) or
use `lunarscope-master reset-mfa` on the server.

Cross-site requests:

| Option | Pros | Cons |
|--------|------|------|
| **`SameSite=Strict` cookie plus a CSRF token per session on every change** | Two layers; tested by a test that every form carries the token | 24 forms and the HTMX requests had to be changed |
| `SameSite=Strict` only (0.2.0 to 0.6.0) | Simple | One layer; a browser that ignores it, or a site on the same registrable domain, could make an admin add a user or delete one |

## Criteria and how the options scored

| Threat | Measure | Tested |
|--------|---------|--------|
| Password guessing | Lockout: 5 wrong passwords per address per minute give 429, and 100 in total lock everyone; the same name and the same answer for unknown users (dummy hash, same timing) | U and M: 12 mutations (login), 4 (lockout per address), 7 (accounts); live with curl |
| Stolen password | TOTP code, each code works once, plus or minus one 30 s step; 5 wrong codes end the attempt; can be required for everyone | U with the RFC test vectors, 17 mutations, live with an independent Python TOTP and a real phone |
| Lost phone | Recovery key logs in and turns two-step login off; counted in the lockout | 11 mutations (one needed an extra test) |
| Cross-site request | CSRF token (SHA-256 of `"csrf:" + session token`, constant-time compare), 403 without it, 413 for bodies over 256 KiB | 10 mutations (one needed an extra test); forged `fetch` gives 403 |
| Session theft | Cookie `HttpOnly; Secure; SameSite=Strict`, 12 h; only the SHA-256 of the session token is stored | U, M, live |
| Abuse by a read-only user | Roles: `admin` and `viewer`; the check sits in `require_login` (a viewer may only send GET, not to settings), not only in hidden buttons | U, M, live (403 on three routes) |

## Decision

Login in the master with named users and the roles admin and viewer, Argon2id
passwords, an audit log of every change, optional TOTP with a recovery key
(which an admin can require for everyone), and a CSRF token on every change.

## Consequences

Good:

- Several layers: password, lockout, second step, recovery key, CSRF token, secure cookie. Tested one by one and in a browser.
- Every change is in the audit log with the user.
- The master refuses to start with a plain password in the password file.

Bad, and accepted:

- **The TOTP secret is stored as is** in the database (it must be, to compute codes) and doubles as the recovery key: anyone with the database can generate codes. Option noted in the test report: encrypt it with a key outside the database.
- Sessions are in memory: a restart logs everyone out.
- The login forms (password, code, recovery key) have no CSRF token, because there is no session yet; they depend on the pending-login cookie, the lockout and `SameSite=Strict`.
- Lockout of 100 attempts over all addresses means an attacker spreading guesses can lock out everybody for a minute.
- The semgrep CSRF rule is excluded because it targets Django, not Tera; a test keeps that safe ([ADR-010](010-ci-self-hosted-runner-and-release-tags.md)).
- The alternatives to TOTP and to our own login are not backed by a research chapter; the research (SQ6) is about what the dashboard shows, not how users log in. Only our own tests so far, no independent penetration test.

## Evidence

- Project plan (V2): scope, "dashboard login with MFA".
- Research Document internship (V2.0): not covered (SQ4 covers the agent channel, SQ6 the dashboard content).
- [change 0.2.0 dashboard login](../phase-3-lunarscope-master/change-0.2.0-dashboard-login.md) (decision table), [change 0.4.0 user accounts](../phase-3-lunarscope-master/change-0.4.0-user-accounts.md), [change 0.4.1 lockout per address](../phase-3-lunarscope-master/change-0.4.1-login-limit-per-address.md), [change 0.6.0 two-step login](../phase-3-lunarscope-master/change-0.6.0-mfa-email.md), [change 0.6.1 recovery key](../phase-3-lunarscope-master/change-0.6.1-mfa-recovery-key.md), [change 0.6.1 CSRF](../phase-3-lunarscope-master/change-0.6.1-csrf-tokens.md).
- [Live test 2026-11-24](../phase-3-lunarscope-master/test-2026-11-24-agent-update-and-mfa.md): independent TOTP, QR decoded with `zbarimg`, real phone (follow-up 2026-11-25).
- [test-report-security](../test-reports/test-report-security.md): S1 to S8, open points 3 and 9.
- [User guide: login and two-step login](../user-guide/user-1-login-and-mfa.md).
