# ADR-001: Rust for the agent and the master

**Status:** Accepted (2026-09-12, research SQ2; confirmed in the architecture design document of 2026-10-17; still valid, see [architecture-as-built.md](../architecture-as-built.md) section 7)

## Context

The agent runs all the time on the customer's production servers, with
read access to files like `/etc/shadow` and `sshd_config`. It must:

- use little RAM and CPU (project plan: no more than 5% CPU during a scan),
- need no interpreter or runtime on the server (the customer is an SMB without
  IT staff; one file to install),
- run on Ubuntu 24.04 LTS,
- not become a hole itself. The product is a security product, so a memory bug
  in the agent would put the very servers at risk that it is meant to protect.

The master does not have these resource limits (it runs on one VPS), but it
holds the data of all servers, and the plan was one language for the whole
project because there is one developer.

## Options considered

| Option | Pros | Cons |
|--------|------|------|
| **Rust** | Native code, no runtime, one static-style binary. Memory safety checked at compile time (no buffer overflows or use-after-free in safe code). One language for agent, master and modules | Steeper learning curve, longer compile times |
| C++ | Same speed and size as Rust in the PoC. Osquery is written in it | No compile-time memory safety. Osquery and the Wazuh agent (C) had CVEs caused by memory errors (research SQ2.2) |
| Go | Native binary, no separate runtime to install. Telegraf is written in Go. Garbage collected, so most memory errors are not possible | Carries its own runtime and GC inside the binary. Not benchmarked in our PoC. Declined in the research for having no compile-time memory safety, and to keep one language across agent and master |
| Java | Memory safe, large ecosystem | Needs a JRE on every server; JVM start-up overhead (see table) |
| Python | Fast to write | Needs an interpreter on every server; slow; hard to ship as one file |

## Criteria and how the options scored

Library research (SQ2.1) and the PoC benchmark (SQ2.3). The PoC agents did the
same four scans (parse `/var/lib/dpkg/status`, read `sshd_config`, read
`/etc/shadow`, scan `/usr/bin` for SUID files), 10 runs each, on Ubuntu 24.04
(LXC on Proxmox), measured with `/usr/bin/time -v`.

| Criterion | Rust | C++ | Java | Python | Go |
|-----------|------|-----|------|--------|----|
| Native binary, no runtime to install | yes | yes | no (JRE) | no (interpreter) | yes |
| Memory safe | yes, at compile time | no | yes (GC) | yes (GC) | yes (GC), but not checked at compile time for data races or `unsafe` |
| Average wall time (PoC) | < 1 ms | < 1 ms | 70 ms | not measured | not measured |
| Peak RSS (PoC) | 584 kB | 584 kB | 43,764 kB (about 75 times Rust) | not measured | not measured |
| Used by existing agents (showroom) | none of the three | Osquery | none | none | Telegraf |

The 584 kB is the minimum process memory (the research says so itself); the
real peak while reading `dpkg/status` is higher. The PoC agents were written
with Claude Sonnet 4.6 (stated in the research, section 3.3).

What the finished agent measures (Ubuntu 24.04 container, agent 0.1.0, release
profile `opt-level = "s"`, [step 19](../phase-2-lunarscope-agent/step-19-release-build.md)):

| Measure | Value |
|---------|-------|
| Binary | 3.1 MiB |
| RSS of the running agent | 4.5 MB, 1 thread |
| Peak heap | 591 kB |
| One scan without `package_scan` | 9 ms |
| One scan with `package_scan` | 1308 ms, caused by the `apt-get -s upgrade` it starts (about 1.5 s and 104 MB RSS in that child process, not in the agent) |

## Decision

Rust for the agent, the master and the shared modules crate.

C++ gives the same performance, so memory safety decided it between the two:
for a security product that runs on customers' servers it is the property that
matters most. Java and Python fall out on overhead and on the runtime they need
on the server.

## Consequences

Good:

- One small binary per component, nothing else to install on the server.
- A whole class of memory bugs is not possible in safe Rust. The agent uses
  `catch_unwind` so a panic in one module becomes a finding instead of a crash.
- `cargo clippy`, `cargo audit` and `cargo deny` fit in CI ([ADR-010](010-ci-self-hosted-runner-and-release-tags.md)).
- One language and one toolchain for a one-person project.

Bad, and accepted:

- Slow builds and a steep learning curve (the CI runner needs a C compiler for `ring` and the bundled SQLite).
- Fewer ready-made security libraries than Python or Go.
- The CPU target (5%) was argued from the PoC, not measured on the finished agent yet. It is part of the phase 4 performance test ([test-plan-phase-4](../test-reports/test-plan-phase-4.md), results empty).
- Go was ruled out on a narrow argument and was never benchmarked. If a reviewer asks "why not Go", the honest answer is: it would probably also have worked; Rust was chosen for compile-time safety and one language across the stack.

## Evidence

- Research Document internship (V2.0, 2026-10-17): SQ2, section 3.1 (library), 3.2 (showroom: Telegraf, Osquery, Wazuh agent), 3.3 (PoC benchmark), 3.4 (ADR).
- Architecture Design Document (V1.0, 2026-10-17): section 7, ADR-001 "Agent language".
- Agent as built: [step 19, release build and memory](../phase-2-lunarscope-agent/step-19-release-build.md), [raw measurements](../phase-2-lunarscope-agent/evidence/step-19-measurements-ubuntu.txt).
- Master as built: [step 32, binary and memory](../phase-3-lunarscope-master/step-32-router-and-server.md) (8.0 MB binary, 8.8 MB RSS at 0.1.0; 14.6 MB binary at 0.6.1, see D17 in [architecture-as-built.md](../architecture-as-built.md)).
- Agent panics become findings: [step 15](../phase-2-lunarscope-agent/step-15-scan-loop.md).
