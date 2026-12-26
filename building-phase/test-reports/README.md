# Test reports

**Date:** 2026-11-30
**Covers:** `lunarscope-master` 0.11.0, `lunarscope-agent` 0.6.0, `lunarscope-modules` 0.3.0

These reports collect what was tested during the building phase and what is
still to do. They summarise the change documents and link to them for the
details. Every report has the same parts: date, scope, method, results table,
conclusions, open issues.

| Report | What it says |
|--------|--------------|
| [Automated tests and mutation checks](test-report-unit-and-mutation.md) | 604 tests pass (master 403, modules 121, agent 80). 367 hand-made mutations: 347 caught at once, 18 needed an extra test, 2 not caught by a test (with reasons) |
| [Live and end-to-end tests](test-report-live-and-end-to-end.md) | Every test with real programs: Ubuntu 24.04, systemd, TLS, Caddy, browser, real phone, the demo agents and the demo server |
| [Security measures and how they were tested](test-report-security.md) | 21 measures (CSRF, MFA, Argon2id, signed updates, TLS 1.3, secrets out of git, `lunarscope_scan`, and more), the scanners in CI, and 13 open points |
| [Test plan and templates for phase 4](test-plan-phase-4.md) | Performance, security and usability tests (SMBs, week 18) with goals, setup, steps, measurements and empty results tables |

## Short summary

- All automated tests pass and the number grew from 219 (2026-11-04) to 604.
- The whole chain works on real systems: install by one command, daily scan,
  dashboard, fixing, signed updates, two-step login, HTTPS with TLS 1.3.
- Not tested yet: a real SMTP server, mail programs, a real OSV.dev lookup
  (unreachable from the sandbox), many servers, an independent security test,
  and users from small businesses. Most are in the phase-4 plan.
- Master 0.11.0 (rate limiting and `vuln_scan`) is built and tested; see
  [its change document](../phase-3-lunarscope-master/change-0.11.0-rate-limit-and-vulnerabilities.md).

See also the [user guide](../user-guide/README.md) and the
[architecture as built](../architecture-as-built.md).
