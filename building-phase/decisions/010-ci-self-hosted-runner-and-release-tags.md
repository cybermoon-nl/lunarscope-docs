# ADR-010: CI on a self-hosted runner with security scanners, and releases through `RELEASE-*` tags

**Status:** Accepted. Pipeline design: 2026-10-17 (design document section 6.5). Made blocking and green: 2026-11-23 (all three repositories). Supply-chain hardening and the cache change: 2026-11-30 (0.11.0). A first test release is planned; none has been made yet.

## Context

Lunarscope is a security product written by one person. Nobody else reviews
the code every day, so the pipeline has to catch what a reviewer would:

- leaked secrets (SMTP password, update signing key, API tokens),
- insecure code patterns,
- vulnerable dependencies (a Rust agent still pulls in dozens of crates),
- a broken build or a failing test before it is released.

It also has to produce the release binaries, and they must not be released by
accident from a work-in-progress branch. The agent binary is signed offline by
hand, not in CI ([ADR-007](007-signed-agent-self-updates.md)).

## Options considered

Where the pipeline runs:

| Option | Pros | Cons |
|--------|------|------|
| **Self-hosted GitHub Actions runner (chosen)** | `~/.cargo` and the build output stay on the machine between runs: faster than downloading and uploading a cache. No limit on build minutes | We maintain the runner: Docker, build tools, ownership of files, Node version. Code from a pull request runs on our own machine; a self-hosted runner should only run code we trust (our own private repos, Dependabot) |
| GitHub-hosted runners | Nothing to maintain, clean machine per run | Cold build for every job unless a cache is uploaded; build minutes are limited (reasoning, not measured) |
| No CI, run checks by hand | Simplest | Checks get skipped; the project plan and design document both require the pipeline |

Which checks (all of them are in the pipeline):

| Check | What it catches | Why it is there |
|-------|-----------------|-----------------|
| gitleaks (full history, plus own rules for `smtp.toml`, the update signing key, passwords in `.toml`) | Secrets in git | The agent and master hold keys; a leak is a high-impact mistake |
| semgrep `--config=auto --error` | Insecure code patterns | Design document: "makes sure no unsafe code passes" |
| `cargo clippy -D warnings`, `cargo fmt --check`, `cargo test --locked` | Quality and regressions | Standard |
| `cargo audit` (RustSec) and `cargo deny` (advisories, licences, duplicate crates, sources) | Known vulnerable dependencies; unexpected sources | Research SQ2.4 names `cargo audit` in CI; `cargo deny` added during the build |
| Pinned actions (commit SHA), pinned container images (version and digest), `--locked`, Dependabot with a 7-day cooldown | Supply chain of the pipeline itself | A moving tag or a fresh malicious release must not run on our runner |

How a release is made:

| Option | Pros | Cons |
|--------|------|------|
| **Build and publish only on a tag `RELEASE-*` (chosen)** | A branch push or a `v*` tag cannot publish by accident; the tag is a deliberate act | Another thing to remember; the signing step is separate |
| Build on every push to `main` | No manual step | Every merge is a release |
| Manual build on the developer's laptop | No CI needed | Not reproducible; no scanning before release |

## Criteria and how the options scored

Real findings of the pipeline (they are the argument that it earns its keep):

| Scanner | Found | Result |
|---------|-------|--------|
| semgrep | 47 (master), 18 (agent), 17 (modules) findings | Fixed to 0. `\|\| true` removed so the job blocks ([fix 0.6.1](../phase-3-lunarscope-master/fix-0.6.1-semgrep-blocking.md)). One rule excluded (the Django CSRF rule, which does not fit Tera) |
| cargo audit / deny | rustls (4 advisories), `rustls-webpki`, `webpki-root-certs`, `ctutils`, `libsqlite3-sys` (SQLite), `url`, `curve25519-dalek` (RUSTSEC-2026-0620, found by CI on 2026-11-30) | All fixed by updating; no advisory is ignored now (`ignore = []`) |
| gitleaks | One false positive (the public RFC 6238 test key in a test) | Test rewritten; 0 leaks in the full history of master, agent and modules |

Cost seen while setting it up: the CI had never passed on the runner until
2026-11-23. Eight separate problems had to be fixed one by one: Docker missing
on the runner, root-owned files left by container jobs, a token to read the
private modules repo, a missing `deny.toml`, and others ([fix 0.6.1](../phase-3-lunarscope-master/fix-0.6.1-ci-runner-and-dependencies.md)). On
2026-11-30 `actions/cache` v6 hung uploading about 1 GB from the runner; it was
replaced by a persistent `CARGO_TARGET_DIR` per job, and every job got
`timeout-minutes: 30` ([fix 0.11.0](../phase-3-lunarscope-master/fix-0.11.0-ci-cache-and-modules-token.md)).

## Decision

- GitHub Actions on the self-hosted runner (`CBMN-Github-Runner`, Ubuntu 24.04), in the master, agent and (until its move) modules repositories. The modules crate has its own jobs inside the master repo since 0.11.0 ([ADR-005](005-scan-modules-crate-and-rule-scans.md)).
- Pushes to `develop`, `feature/**` and `fix/**` and pull requests to `main` or `develop` run: gitleaks, semgrep, lint, tests, `cargo audit` and `cargo deny`. Semgrep and gitleaks block the build.
- The release job runs only on tags that start with `RELEASE-`, builds the binary and publishes it as a GitHub Release. The agent binary is not signed there.

## Consequences

Good:

- Real vulnerabilities and one false secret were found and fixed before a release.
- Reproducible builds with `--locked`; a pinned and cooled-down supply chain.
- The runner keeps its build cache, so jobs are fast.

Bad, and accepted:

- The runner is a machine we must keep alive, with Docker and a C compiler, and it has Node 24 requirements (runner 2.327.1 or newer). It runs our code, so nobody else's pull request should run on it.
- A token (`MODULES_READ_TOKEN`) is needed to read the private repositories; since the modules move it needs read access to the whole master repository ([ADR-005](005-scan-modules-crate-and-rule-scans.md)).
- Semgrep excludes one rule; a test (`every_form_on_the_pages_carries_the_csrf_token_of_the_session`) covers the gap.
- `cargo audit` and `cargo deny` were not run locally for the 0.6.1 fixes, only in CI.
- No release has been made through the pipeline yet (the first test release is planned), so the `RELEASE-*` job is verified by reading the workflow and the earlier runs, not by a published release.
- The reason for choosing a self-hosted runner over GitHub-hosted ones is not written down in the design document (it states only that the pipeline runs on one). The speed and cache argument above comes from the 0.11.0 change.

## Evidence

- Architecture Design Document (V1.0): section 6.5 (pipeline), section 7 ADR-001 (clippy and audit as implications). Research Document internship (V2.0): SQ2, section 3.4 (clippy and audit in CI).
- [change 0.4.0 CI and dependencies](../phase-3-lunarscope-master/change-0.4.0-ci-and-dependencies.md), [fix 0.6.1 semgrep blocks the build](../phase-3-lunarscope-master/fix-0.6.1-semgrep-blocking.md), [fix 0.6.1 CI runner and dependencies](../phase-3-lunarscope-master/fix-0.6.1-ci-runner-and-dependencies.md), [fix 0.8.0 secrets out of git](../phase-3-lunarscope-master/fix-0.8.0-secrets-out-of-git.md), [fix 0.11.0 CI cache and token](../phase-3-lunarscope-master/fix-0.11.0-ci-cache-and-modules-token.md), [change 0.11.0 section 4](../phase-3-lunarscope-master/change-0.11.0-rate-limit-and-vulnerabilities.md).
- [test-report-security](../test-reports/test-report-security.md): section 3.2 (scanners in CI) and open points 7 to 9.
- Workflow: `lunarscope-master/.github/workflows/ci.yml` (release job: `if: startsWith(github.ref, 'refs/tags/RELEASE-')`).
