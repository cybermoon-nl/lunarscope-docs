# Decision records

Written 2026-12-01, after the feedback "make sure all your major decisions
are well supported". Each file records one major decision: the problem and
constraints, the options that were really considered with their pros and cons,
how they scored (with numbers where the research or a test gave them), what was
decided, what it costs, and where the evidence is.

The project plan (risk 1) promised that "all decisions are documented in ADRs
so context is never lost". The design document of 2026-10-17 has four ADRs
(agent language, master stack, communication, module architecture). These
records go further: they cover what was decided during the build, they add the
numbers measured on the finished system, and they say where a decision is
still weakly supported.

| ID | Decision | Status | Date |
|----|----------|--------|------|
| [ADR-001](001-rust-for-agent-and-master.md) | Rust for the agent and the master (not Go, C++, Java, Python) | Accepted | 2026-09-12 |
| [ADR-002](002-agent-pushes-to-master.md) | The agent pushes to the master over HTTPS; the master never connects to agents. Offline status for silent agents | Accepted; offline status accepted, implemented in master 0.12.0 (2026-12-01) | 2026-09-19 (offline status 2026-12-01) |
| [ADR-003](003-sqlite-database.md) | SQLite as the database (not PostgreSQL) | Accepted | 2026-09-15 |
| [ADR-004](004-server-rendered-dashboard-tera-htmx.md) | Server-rendered dashboard with Tera and HTMX (not a SPA) | Accepted | 2026-09-15 |
| [ADR-005](005-scan-modules-crate-and-rule-scans.md) | Scan modules as a shared Rust crate, plus rule scans defined on the master; modules crate moved into the master repo | Accepted | 2026-09-22 (rule scans 2026-11-16, move 2026-11-30) |
| [ADR-006](006-agent-master-channel-security.md) | Channel security: TLS 1.3 only, API key per agent stored as SHA-256, one-time install links, timestamp, rate limiting | Accepted | 2026-09-19 (changed 2026-11-04 to 2026-11-30) |
| [ADR-007](007-signed-agent-self-updates.md) | Signed agent self-updates, Ed25519 key offline | Accepted | 2026-11-16 |
| [ADR-008](008-vulnerability-lookup-via-osv-on-master.md) | Vulnerability lookup through OSV.dev, done by the master | Accepted | 2026-11-30 |
| [ADR-009](009-dashboard-login-argon2-totp-csrf.md) | Dashboard login: Argon2id, optional TOTP, CSRF tokens | Accepted | 2026-11-16 (MFA, CSRF 2026-11-23) |
| [ADR-010](010-ci-self-hosted-runner-and-release-tags.md) | CI on a self-hosted runner with gitleaks, semgrep, cargo-deny and cargo-audit; releases through `RELEASE-*` tags | Accepted | 2026-10-17 (green 2026-11-23) |
| [ADR-011](011-master-validates-findings.md) | The master validates findings: structure always, severity per check from 0.12.0 | Structure accepted; severity check accepted, implemented in master 0.12.0 (2026-12-01) | 2026-11-04 (severity check 2026-12-01) |

"Implemented in master 0.12.0" means: built, tested and released on
2026-12-01 (master 0.12.0, agent 0.6.1, modules 0.4.0). The evidence is in
[change 0.12.0](../phase-3-lunarscope-master/change-0.12.0-mentor-feedback-offline-resend-severity.md)
(tests, mutation checks, live test), linked from ADR-002 and ADR-011.

## Where the support is weak

Said openly, so it can be strengthened before the hand-in:

| ADR | What is thin |
|-----|--------------|
| ADR-001 | Go was never benchmarked; it was declined on one argument (no compile-time safety). The CPU limit of 5% has not been measured on the finished agent yet (phase 4 test) |
| ADR-002 | The research compared protocols, not push against pull. Options B (SSH pull), C and D rest on the showroom, the design document and reasoning |
| ADR-003 | Only 2 simulated agents in the PoC; no test with many agents writing |
| ADR-004 | Usability for non-technical users is not tested yet (usability test with SMBs, week 18) |
| ADR-007 | The change document keeps only the chosen option; the other options are reconstructed |
| ADR-009 | No research chapter on login; TOTP against other second steps is reasoning |
| ADR-010 | The reason for a self-hosted runner is not written down in the design |

## How an ADR is written

Title, Status (accepted or superseded, with date), Context, Options considered,
Criteria and how the options scored, Decision, Consequences (good and bad),
Evidence. Links to files in this repository are relative. Research chapters
(the Research Document internship V2.0, the Projectplan V2, the Architecture
Design Document V1.0) are named by document and section, because those
documents are not in this repository.

The numbering ADR-001 to ADR-011 is new. The four ADRs in the design document
(ADR-001 "Agent language", ADR-002 "Master node stack", ADR-003
"Communication protocol", ADR-004 "Module architecture") are covered by
ADR-001, ADR-003 and ADR-004, ADR-002 and ADR-006, and ADR-005 here.
[architecture-as-built.md](../architecture-as-built.md) section 7 still uses
the design numbering.

See also: [feedback log](../feedback-log.md), [architecture as built](../architecture-as-built.md).
