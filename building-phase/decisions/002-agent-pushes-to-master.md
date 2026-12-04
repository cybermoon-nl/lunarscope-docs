# ADR-002: The agent pushes to the master; the master never connects to agents

**Status:** Accepted (2026-09-19, research SQ4; design document 2026-10-17).
The detail "the master shows an agent as offline after a few minutes without contact" is **accepted, implemented in master 0.12.0 (2026-12-01)**, together with the agent resend in agent 0.6.1 ([change 0.12.0](../phase-3-lunarscope-master/change-0.12.0-mentor-feedback-offline-resend-severity.md)).

## Context

Lunarscope has agents on customer servers and one master on a VPS. Someone has
to start each connection. Requirements:

- The customer is an SMB without IT staff. Opening an inbound port or handing
  out SSH access on every server is a big ask.
- The master must not be a key to all servers. If the master is broken into,
  that should not mean every customer server is broken into (see also
  [ADR-007](007-signed-agent-self-updates.md)).
- The scan must see the inside of the server (packages, `sshd_config`, file
  modes, accounts), not only what is visible from the network.
- Few moving parts: no extra broker or service.

## Options considered

| Option | Pros | Cons |
|--------|------|------|
| **A. Agent pushes results over HTTPS (chosen)** | Outbound connection on port 443 only: no inbound port on the customer server. The master holds no credentials for the servers. Sees the local configuration. Stateless: an agent can restart and just send again | The master does not notice by itself when an agent stops (see "Consequences" and the mentor's remark) |
| B. Master pulls over SSH (agentless, like Vuls) | Nothing to install on the server | The master needs SSH credentials for every server: a hacked master means every server is hacked. Needs inbound SSH on every customer server. SSH access for a scanner is a thing an SMB must configure by hand |
| C. Network scanner from outside (OpenVAS/Greenbone) | Nothing to install | Sees only network-visible services. Cannot check PAM, file permissions, SUID files, accounts, or packages that expose no port (research SQ1.2.2). Heavy to run, enterprise edition about 5000 euro per year |
| D. Agent opens a port and the master calls it | Master decides when | Inbound port on the customer's firewall, plus TLS and authentication on the agent side too: more attack surface exactly on the machines we protect |
| E. Persistent connection (WebSocket, MQTT broker) | Master sees at once when an agent is gone; master can send commands | Needs a long-lived connection or an extra broker service; research SQ4.1 judged both too heavy for periodic scans. A command channel is also the thing we do not want to give the master ([ADR-005](005-scan-modules-crate-and-rule-scans.md), [ADR-007](007-signed-agent-self-updates.md)) |

Options A and E use the same direction (the agent connects out); they differ in
whether the connection stays open. The research compared the protocols
(REST, gRPC, MQTT, WebSocket) in SQ4.1. It did not compare B, C and D with A
directly; those rows rest on the showroom (OpenVAS, Vuls, Lynis in SQ1.2 and
SQ6.2), on the design document (section 2.1: "the master node has no direct
access to the customers' servers"; section 6.1: "no incoming ports have to be
opened"), and on reasoning.

## Criteria and how the options scored

| Criterion | A push | B SSH pull | C network scan | D agent listens | E persistent |
|-----------|--------|-----------|----------------|-----------------|--------------|
| Inbound port on the customer server | none | SSH (22) | the scanned services | yes | none |
| Master holds credentials for all servers | no (one key per agent, the other way round) | yes | no | no | no |
| Sees local config and packages | yes | yes | no | yes | yes |
| Extra service to run | no | no | scanner with feed | no | broker (MQTT) or none (WebSocket) |
| Master notices a dead agent by itself | no (needs the measure below) | yes (connection fails) | yes | yes | yes |
| Works from behind NAT / customer firewall | yes | no | no | no | yes |

## Decision

Agents push. An agent connects out to the master over HTTPS (TLS 1.3, see
[ADR-006](006-agent-master-channel-security.md)): it fetches its configuration
(`GET /api/agent-config`), sends findings (`POST /api/scan-result`) and tells
when a module is complete (`POST /api/scan-complete`). The master only answers.
It never opens a connection to an agent. What the master wants an agent to do
(new scan time, new rule scan, update offer) is put in the answer to the
agent's next configuration request.

### Mentor remark: "with a push mechanism you don't see when an agent is down"

Gianni (2026-11-05) pointed at the weak spot of option A. How it is handled:

1. **Already in place:** every agent asks for its configuration **every
   minute** (agent 0.4.1; 5 minutes before). The master stores the time of
   each poll (`agents.checked_in`) next to the time of the last scan result
   (`agents.last_seen`), so it knows the last contact.
2. **Already in place:** "stale". A server that sent no scan result for more
   than 25 hours (daily scan plus margin) is marked stale on the dashboard.
   That detects a missing scan, but only after a day.
3. **Accepted, implemented in master 0.12.0 (2026-12-01):** "offline". A
   server whose agent has not polled for 300 seconds (5 minutes, 5 missed
   polls: `OFFLINE_AFTER_SECONDS` in `src/routes/dashboard.rs`) is offline.
   The dashboard shows a red dot and a notice, the Servers page an `OFFLINE`
   badge, and the Servers and server pages show "Last contact" (red when
   offline). An agent that has never checked in is new, not offline. Offline
   (agent not in contact) and stale (scan results too old) are two separate
   statuses.
4. **Agent resend (agent 0.6.1):** after a round in which the master could not
   be reached, the agent scans and sends again after 300 seconds, until it
   works or the scheduled scan comes first. It does not resend after a 401 or
   rejected findings, nothing is stacked, and the scan schedule is unchanged.

## Consequences

Good:

- No inbound port and no remote credentials: a hacked master cannot log in to
  customer servers. This is the base of the security argument in
  [ADR-005](005-scan-modules-crate-and-rule-scans.md) and [ADR-007](007-signed-agent-self-updates.md).
- Works from behind NAT and customer firewalls; install is one command.
- Easy to run: one master on port 443.

Bad, and accepted:

- The master learns about a failure late unless it watches the contact time.
  The offline status (0.12.0) fixes this for "agent not running" and "server
  down"; it cannot tell the two apart. It also says nothing when the master
  itself is down (agents just keep retrying, see the
  [feedback log](../feedback-log.md)).
- Commands (scan now, update) are delayed by up to the poll interval of one
  minute.
- A scan that takes longer than the offline limit (not seen so far: the
  slowest, `apt-get`, takes about 1.5 s) would show a false offline, because
  the agent does not poll while it scans.

## Evidence

- Research Document internship (V2.0): SQ4, section 5.1 (protocols and authentication), 5.2 (Wazuh, Telegraf, Netdata), 5.4 (decision and sequence diagram); SQ1, section 2.2.2 (OpenVAS scans from the outside), 2.2.1 (Lynis has no agent or central view), 7.2 (Vuls is agentless).
- Architecture Design Document (V1.0): sections 2.1, 6.1, 7 (ADR-003).
- Agent API as built: [architecture-as-built.md](../architecture-as-built.md), section 5.1; agent poll every minute: [change-0.5.0-ui-feedback](../phase-3-lunarscope-master/change-0.5.0-ui-feedback.md) (third round, point 4) and `CONFIG_POLL_SECONDS` in `lunarscope-agent/src/main.rs`.
- Stale after 25 h: [agent change 0.2.0](../phase-2-lunarscope-agent/change-0.2.0-daily-scan-time.md).
- Agent retry and no stacking of results: [step 17/18 outage run](../phase-2-lunarscope-agent/evidence/step-17-18-loop-with-master-outage.txt) and [fix 0.3.0 stale findings](../phase-3-lunarscope-master/fix-0.3.0-stale-findings.md).
- Mentor remark and follow-up: [feedback-log.md](../feedback-log.md), Gianni 2026-11-05.
- Offline status and agent resend: [change 0.12.0](../phase-3-lunarscope-master/change-0.12.0-mentor-feedback-offline-resend-severity.md). Master 409 tests and agent 82 tests; mutations O1 to O4 (offline) and A1 to A3 (resend) all caught. Live test 2026-12-01: master stopped at 10:10:40 and started at 10:11:08, the agent resent at 10:16 (18 findings accepted) and the next daily scan stayed at 09:11 UTC; with the agent stopped, the dashboard and Servers page showed the server offline after 6 minutes.
