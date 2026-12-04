# ADR-005: Scan modules as a shared Rust crate, plus rule scans defined on the master

**Status:** Accepted. Trait-based modules: 2026-09-22 (research SQ5), design document 2026-10-17. Rule scans added 2026-11-16 (master and agent 0.3.0). Modules crate moved into the master repository 2026-11-30 (modules 0.3.0).
This decision extends design ADR-004 "Module architecture"; it does not replace it.

## Context

Requirements from the project plan and the interviews:

- New scan types can be added without changing the core of the product.
- Scans can be switched on and off per server (Company A: her dashboard VPS
  needs more scans than her website VPS).
- The checks must be the same everywhere and tested; the same code runs in the
  agent and in tests.
- Security product: the master must not be able to make every customer server
  run arbitrary code ([ADR-002](002-agent-pushes-to-master.md), [ADR-007](007-signed-agent-self-updates.md)).
- One developer and a short internship: adding a check must be cheap.

## Options considered

| Option | Pros | Cons |
|--------|------|------|
| **1. Rust trait `ScanModule` in a shared crate, registered at compile time (chosen for built-in checks)** | The compiler refuses a module that does not implement the whole trait. No dynamic loading. Same crate is used by the agent and by tests | A new built-in module needs a new agent build and release |
| 2. Dynamic plugins (`.so` loaded with `libloading`) | Add a module without rebuilding the agent | No stable Rust ABI; needs `unsafe` and careful lifetimes; a bad plugin brings memory errors into a security agent (research SQ5.1, design ADR-004) |
| 3. Scripts (Lynis-style shell plugins, Nmap NSE-style Lua) | Easy to add; non-developers could write them | No compile-time check, errors only at run time (Lynis, research SQ5.2). Adds an interpreter or scripting engine, a bigger attack surface, and lets the master send code that runs on servers |
| 4. Wrap or call Lynis | 246 ready-made tests (research SQ1.2.1) | Lynis must be installed on every server; plain-text output made for people, not a structured format; no CVE lookup of packages; we would depend on and re-parse its output. Would not teach us or show our own design |
| 5. Each module a separate process | Isolation | Inter-process communication and crash handling are too much for the scale (design ADR-004) |
| 6. Data-only rule scans (Wazuh SCA style: YAML policy files) | No code, no new agent release, the master cannot make agents run commands | Less flexible than code; only the test types the agent knows |
| 7. Everything hard-coded in the agent | Simplest | Every change touches core code and risks regressions (design ADR-004) |

Options 1 and 6 are combined: code for checks that need real logic
(`package_scan`, `ssh_scan`, ...), data for simple "file/setting/package
should (not) be like this" checks.

## Criteria and how the options scored

PoC for option 1 (research SQ5.4, [code](../../SQ6/module-poc/), measured on Fedora 44, release build, 10 runs):

| Measure | Result |
|---------|--------|
| Binary with 3 modules | 1004 kB |
| Wall time, 3 modules | 15.6 ms (dominated by reading a 28,807-row `dpkg/status`) |
| Peak memory | 3596 kB |
| Adding a 4th module | 3 steps, 2.3 s in total (2.2 s incremental build) |
| Core files changed (`lib.rs`, `main.rs`) | 0 |

| Criterion | 1 trait | 2 dynamic | 3 scripts | 4 Lynis | 6 rule scans |
|-----------|---------|-----------|-----------|---------|--------------|
| Compile-time check | yes | no (ABI) | no | no | no, but the master and the agent validate the rule file |
| New check without a new agent release | no | yes | yes | yes | yes |
| Master can make agents run arbitrary code | no | yes (a plugin is code) | yes | no | no (six fixed test types, none runs a command line) |
| Needs something installed on the server | no | no | interpreter | Lynis | no |

## Decision

1. **Built-in modules** implement the trait `ScanModule` (`name`, `description`,
   `run() -> Vec<Finding>`, `Send + Sync`) in the shared crate. Current
   modules: `ssh_scan`, `firewall_scan`, `package_scan`, `lunarscope_scan`,
   `services_scan`, `account_scan`, `file_perms_scan`.
2. **Rule scans** are checks written as TOML on the master and sent to the
   agents as JSON. The agent runs them with six fixed test types
   (`file_exists`, `file_contains`, `config_value`, `file_mode_max`,
   `service_active`, `package_installed`). No test type takes a command, paths
   must be absolute without `..`, and names are restricted so they can be
   passed to a command as one argument.
3. **Which scans run, on which server, and when** is decided on the master
   (switches per agent), not in the agent's `config.toml` (as-built difference D1).
4. **2026-11-30: the modules crate moved into the master repo**
   (`lunarscope-master/modules/`, standalone crate with its own `Cargo.lock` and
   `deny.toml`). The agent depends on it via the git tag `modules-v0.3.0`.

Why the move (change 0.11.0, and the CI problems before it): one repository
and one CI for what the master and agent share, instead of three. With the
separate private repo, the agent CI could not fetch the modules without an
extra access token (CI failure no. 6 in [fix 0.6.1](../phase-3-lunarscope-master/fix-0.6.1-ci-runner-and-dependencies.md)),
and the modules crate had its own copy of the CI setup to keep in sync. The
master also needs the modules crate for ADR-011 (published expected severities).

## Consequences

Good:

- The same checks run in the agent and in tests; the module unit tests run in the master CI.
- Simple checks need no release: write a rule on the master, the agent picks it up within a minute. A hacked master can change *what is checked*, not make servers run a command.
- Adding a check is cheap (change 0.3.0 added 17 checks as rules and module code in one go, with 21 mutation checks).

Bad, and accepted:

- Two ways to write a check, with different power. Complex logic still needs a Rust module and an agent release (signed update, [ADR-007](007-signed-agent-self-updates.md)).
- The research said the master "does not have to manage the individual module configurations" (SQ5.3); as built it does (D1). The reason was the dashboard requirement to change scans without logging in on every server.
- The agent's CI token (`MODULES_READ_TOKEN`) now needs read access to the whole master repository, not only a small modules repo. This is a wider permission than before.
- The modules crate is a standalone crate in a sub folder, not a Cargo workspace. The reason for that choice is not written down in the change document.
- Agent and modules are tied by a git tag; a new modules version needs a tag in the master repo and a bump in the agent.
- No performance numbers for rule scans exist yet.

## Evidence

- Research Document internship (V2.0): SQ5, section 6.1 (patterns), 6.2 (Lynis, Nmap NSE, Osquery, Wazuh SCA), 6.3 (interface), 6.4 (PoC), 6.5 (conclusion); SQ1, section 2.2.1 (Lynis).
- Architecture Design Document (V1.0): section 3.3, section 7 ADR-004.
- PoC: [SQ6/module-poc](../../SQ6/module-poc/) (the folder name SQ6 holds the SQ5 PoC), with `measure.sh` and `add_module_test.sh`.
- Rule scans: [change 0.3.0 agent management](../phase-3-lunarscope-master/change-0.3.0-agent-management.md) ("Decisions" table, test types, S14 in [test-report-security](../test-reports/test-report-security.md)).
- Modules move: [change 0.11.0 section 3](../phase-3-lunarscope-master/change-0.11.0-rate-limit-and-vulnerabilities.md), [fix 0.11.0 CI](../phase-3-lunarscope-master/fix-0.11.0-ci-cache-and-modules-token.md).
- More checks: [change 0.2.0 `lunarscope_scan`](../phase-1-lunarscope-modules/change-0.2.0-lunarscope-scan.md), [change 0.3.0 SQ1 checks](../phase-1-lunarscope-modules/change-0.3.0-sq1-checks.md).
- Differences with the design: D1, D13, D19 in [architecture-as-built.md](../architecture-as-built.md).
