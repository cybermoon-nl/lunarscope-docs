# Change 0.12.0: offline status, resending, and severity checks (mentor feedback)

Versions: master 0.12.0, agent 0.6.1, modules 0.4.0. Date: 2026-12-01.

This change answers the three questions of the external mentor (Gianni,
2026-11-05) with code instead of explanation only. See
[feedback-log](../feedback-log.md), and the decisions
[ADR-002](../decisions/002-agent-pushes-to-master.md) and
[ADR-011](../decisions/011-master-validates-findings.md).

## 1. "With a push mechanism you don't see when an agent is down"

**Before:** a server was only marked "stale" after **25 hours** without
scan results.

Agents already asked the master for their configuration every minute
(since agent 0.4.1). The master stored that as `checked_in`, but the
dashboard did not use it.

**Now (master 0.12.0):** a server is **offline** after
`OFFLINE_AFTER_SECONDS = 300` (5 missed polls) without contact.

- **Dashboard:** a red status dot and the notice "No contact for more than
  5 minutes with: *host*", with what to check (is the server on, is the
  agent running, can it reach the master).
- **Servers page:** an `OFFLINE` badge on the card, and the new line "Last
  contact", in red when it is offline.
- **Server page:** "Last contact", in red when it is offline.
- An agent that never checked in is new, not offline.
- The 25-hour "stale" status for missing scan results stays as it was.

## 2. "What happens if the agent can't reach the master?"

**Before (agent ≤ 0.6.0):**
- At startup, the agent tries to fetch its configuration every 60 s
  until it works.
- While running, it keeps its old configuration and keeps scanning on
  schedule.
- If sending fails, that round stops, and nothing is stacked or queued.
  `scan-complete` is not sent, so the master doesn't mark anything as
  fixed by mistake.
- The next round sends the full current state, and the master keeps the
  latest result per check.
- **Weak point:** with a daily scan, the master stayed one day behind.

**Now (agent 0.6.1):** after a round in which the master could not be
reached, the agent scans and sends again after `RESEND_SECONDS = 300` (5
minutes). It keeps doing that until it works, or until the scheduled
scan comes first.

- **Nothing stacks up:** each round sends the current state again (a scan
  takes milliseconds).
- **401 is not resent:** that needs a new key, so the agent doesn't keep
  trying.
- **Rejected findings are not resent either:** they would be rejected
  again.
- **The scan schedule stays the same:** a resend doesn't count as the
  daily scan.

Code: `Round { all_accepted, resend }` from `cycle()`, `resend_needed()`,
`wake_target()` in the agent's `src/main.rs`.

## 3. "Does the master check only the structure, or also whether the severity is right?"

**Before:** the master checked only the form:
- the API key, and that the `agent_id` belongs to it;
- the JSON, and that the severity is one of the five values;
- the length of each text field;
- that the timestamp is within 60 s of the master's clock;
- the size of the request.

**Now (master 0.12.0, modules 0.4.0):** the master also checks the
*content*. The severity must fit the check.

- **Built-in scans:** the modules crate now publishes, per check, every
  severity the module can report (`CheckSpec`, `check_spec`, `checks`).
  - The modules' own tests check that their findings stay within the spec.
    For most modules, every listed severity must also occur in a test.
  - The master depends on the crate via `path = "modules"`.
  - Example: `ssh_permit_root_login` may be High or Pass. Low is refused
    with 400 `severity Low is not possible for
    ssh_scan/ssh_permit_root_login (possible: High, Pass)`, and the master
    logs it.
  - A check the master doesn't know (an agent with other modules) is
    accepted, because the master can't judge it. This includes the
    agent's own `<module>_crashed`.
- **Rule scans:** the severity in the master's own rule definition, or
  Pass, or Low. The agent reports Low when it could not do a test. A check
  name that isn't in the rule is refused.
- **`vuln_scan`:** only the master makes these findings, so an agent
  can't send them.
- **License (cargo-deny):** the master's `deny.toml` names the license of
  the modules crate, the same way as the agent's.

## Checks

| Check | Result |
|-------|--------|
| Master `cargo test` | 409/409 (new: offline on the dashboard, card and server page, the offline boundary, severity refused or accepted per module, rule scan severities) |
| Modules `cargo test` | 120 + 11 (the spec per module, every module's findings within its spec) |
| Agent `cargo test` (against modules 0.4.0) | 82/82 (new: unreachable master means resend, `wake_target`, `resend_needed`) |
| fmt and clippy `-D warnings` | clean (all three) |

Mutation checks (each change made, the tests run, the change reverted):

| # | Mutation | Caught |
|---|----------|--------|
| O1 | Offline already at exactly 300 s | yes |
| O2 | Dashboard status never offline | yes |
| O3 | Servers card never offline | yes |
| O4 | Server page never offline | yes |
| S1 | Wrong severity not refused | yes (2 tests) |
| S2 | Unknown check refused | yes |
| S3 | Rule scan "could not check" (Low) refused | **only after** the test used a rule check that isn't Low itself |
| S4 | Agents may send `vuln_scan` findings | yes |
| A1 | A 401 is resent | yes (2 tests) |
| A2 | A resend after the next scheduled scan | yes |
| A3 | Never resend | yes |
| Modules M1–M9 | Drop or add a severity in a spec | dropping 6/6 caught. Adding: 1 of 3 caught; extra severities in the account and lunarscope specs are not caught. That is harmless: the master only becomes a bit more lenient |

Live test, 2026-12-01, on 127.0.0.1:3082 (release builds, master 0.12.0,
agent 0.6.1):

| Step | Result |
|------|--------|
| Agent with all 7 modules, real findings on this laptop | 18 findings, all accepted: the specs fit what the modules really report |
| Scan time set to 10:11; master stopped at 10:10:40 | `accepted 0, rejected 0, not sent 18`, then "the master could not be reached; scanning and sending again in 5 min" |
| Master started again at 10:11:08 | At 10:16 "sending the results again", 18 accepted. The next daily scan stayed at 09:11 UTC |
| `POST /api/scan-result` with `ssh_permit_root_login` set to Low, then High | 400 with the reason, and the master logs "refused a finding…"; 200 for High |
| Agent stopped, last contact 6 min ago | Dashboard: red dot and "Al meer dan 5 minuten geen contact met: live-01". Servers page: `OFFLINE` badge and "Laatste contact" in red |

## Open points

- The offline status is only on the dashboard. The e-mail report does not
  mention offline servers yet, and there is no separate alert mail.
- Agents before 0.4.1 poll every 5 minutes and would flicker offline. All
  known agents are 0.5 or newer.
- A rule scan whose severity was just changed: until the agent has the new
  definition (within a minute), its findings with the old severity are
  refused.
