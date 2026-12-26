# ADR-007: Signed agent self-updates with an offline key

**Status:** Accepted (2026-11-16, master and agent 0.4.0). Not in the research or the design document ("no update mechanism", D15 in [architecture-as-built.md](../architecture-as-built.md)); decided during the build. Hardened by [fix 0.10.0](../phase-3-lunarscope-master/fix-0.10.0-stuck-agent-updates.md).

## Context

Agents run on the customer's servers, as the binary that systemd starts.
Whoever can replace that binary can run code on every monitored server. Bugs
will be found in the agent, so there must be a way to update it without
visiting every server. The risk is that the update path becomes the way in:

- The master is reachable from the internet. If it is broken into, an update
  channel that trusts the master means every customer server is broken into
  ([ADR-002](002-agent-pushes-to-master.md): the master was designed to hold
  no credentials for the servers).
- An old, signed release with a known bug must not be installable again.
- The customer is an SMB without IT staff: no apt repository to configure and
  no manual download per server.

## Options considered

| Option | Pros | Cons |
|--------|------|------|
| **A. Master offers a binary signed offline with Ed25519; agent verifies (chosen)** | A hacked master can choose *when* an agent updates but not *what* it installs. Public key is built into the agent. No extra infrastructure | The private key is one file on the developer's laptop. A new release needs signing by hand. Losing the key means reinstalling every agent |
| B. Master offers a binary, agent trusts HTTPS and a SHA-256 from the master | Simple | A hacked master swaps both binary and hash: code execution on every server |
| C. Master signs with a key stored on the master | Release signing could run in CI or on the master | Same weakness as B: whoever owns the master owns the key |
| D. Own apt repository with signed packages (`unattended-upgrades`) | Standard on Ubuntu, key handling known | A repository to host and keep up (aptly or similar), GPG key management, packaging (`.deb`), a dependency on `apt` configuration on every server; heavier than one binary. Not evaluated in the research or the build docs; reasoning only |
| E. No self-update; reinstall by hand with the install command | Nothing to build | The admin must visit every server for every fix; a security fix would stay unapplied |
| F. Ship new checks as agent updates | Any check possible | Every new scan needs a build, signing and release; rejected for scans in [change 0.3.0](../phase-3-lunarscope-master/change-0.3.0-agent-management.md): simple checks go in as rule scans ([ADR-005](005-scan-modules-crate-and-rule-scans.md)) |

The change document records only the chosen option ("Signed, key offline",
chosen by the user) and why the master must not decide what runs. Options B to
F are reconstructed here from the problem; they are not from a research chapter.

## Criteria and how the options scored

| Criterion | A | B | C | D | E |
|-----------|---|---|---|---|---|
| A hacked master can make servers run its code | no | yes | yes | no (key is not on the master) | no |
| Rollback to an old signed version | refused (only newer versions) | depends | depends | depends on pinning | n/a |
| Infrastructure to run | none | none | none | apt repository | none |
| Admin effort per server | none (button "Update" or "Update all") | none | none | none after set-up | high |
| Effort per release | build, sign (`update-sign`), restart master | build | build | package, sign, publish | build |

How it works (details in [change 0.4.0](../phase-3-lunarscope-master/change-0.4.0-agent-self-update.md)):

- `update-keygen` makes an Ed25519 pair; the private key never goes to the master; the public key (`update-key.pub`) is built into the agent.
- The signature covers `version` and `sha256`, so a signature cannot be reused with another version number or another binary.
- The agent checks the offer (only newer, key built in), the download (signature with `verify_strict`, SHA-256, at most 64 MiB), and stages it. It exits with code 75, and systemd runs `apply-update` as root, which checks the staged bytes again before replacing `/usr/local/bin/lunarscope-agent`. If the agent's own user were taken over, it still cannot swap the file.
- The master only checks that the `.sig` belongs to the binary; it never holds the key.
- Since 0.10.0 a failed update is reported to the master (`POST /api/update-failed`), shown as "Update failed: ..." or "stuck", and retried after 10 minutes.

## Decision

Option A. Releases are signed offline on the administrator's laptop; the master
only passes the signed offer on; the agent verifies it twice, the second time
as root.

## Consequences

Good:

- The attack case "the master is hacked and pushes its own binary" fails by design and by test (signed with another key: refused).
- No downgrade to an old signed release.
- One button per server or for all servers in Settings, with the version, status and a reason when it fails.

Bad, and accepted:

- **No key revocation.** If the update key is lost or stolen, a new pair is made and every agent must be reinstalled. The report lists this as open point 4.
- Agents built without a key in `update-key.pub` never update. Agents built before the key existed refuse all updates and needed one reinstall.
- Signing is a manual step on one machine: a single point of failure for releases. The CI does not sign (by design).
- The master can hold back an update or delay it for an agent, though not change what is installed.
- An agent with a bug in `apply-update` itself cannot update through this path; it needs a manual reinstall.

## Evidence

- Not in the research document or the design document (D15: "no update mechanism"). The decision was taken while building.
- [change 0.4.0 agent self-update](../phase-3-lunarscope-master/change-0.4.0-agent-self-update.md): choice, what is signed, two checks, 16 mutation checks (all caught; two needed an extra test), end-to-end run in a container.
- [Live test 2026-11-24](../phase-3-lunarscope-master/test-2026-11-24-agent-update-and-mfa.md): signed update 0.5.0 to 0.5.1 with a throwaway key; four refusal cases (no signature, older version, other key, binary changed after signing); follow-up 2026-11-25 with the real release key on four demo agents.
- [fix 0.10.0](../phase-3-lunarscope-master/fix-0.10.0-stuck-agent-updates.md): failed updates are reported and retried.
- [test-report-security](../test-reports/test-report-security.md): S13 and open point 4.
- Sequence diagram: [sequence-diagram-self-update-as-built.drawio](../diagrams/sequence-diagram-self-update-as-built.drawio).
