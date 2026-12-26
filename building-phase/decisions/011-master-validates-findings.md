# ADR-011: The master validates what agents send, in structure and (from 0.12.0) in content

**Status:** Structure checks: accepted 2026-11-04 (master 0.1.0, step 25), still valid. Severity checks per check: **accepted, implemented in master 0.12.0 (2026-12-01)**, with modules 0.4.0 and agent 0.6.1. Evidence: [change 0.12.0](../phase-3-lunarscope-master/change-0.12.0-mentor-feedback-offline-resend-severity.md).

## Context

The master takes findings from agents over the internet. An agent is software
on a customer's server; a bug, a wrong version, a bad rule scan or a taken-over
server can all send data that the master should not just trust. The master also
stores that data and shows it to people who act on it. The mentor asked
(Gianni, 2026-11-05): "does the master check the data only structurally, or
also whether the content, for example the severity, is right?" At that time the
answer was: only structurally.

## Options considered

| Option | Pros | Cons |
|--------|------|------|
| A. Structure only | Simple; the master does not need to know the checks; a newer agent with a new check keeps working | A wrong severity (bug, tampered rule, other agent version) goes straight to the dashboard, the score and the e-mail report |
| **B. Structure plus a check that the severity fits the check (chosen for 0.12.0)** | Catches wrong severities from bugs and tampered definitions; the master and the report stay consistent; limits what a misbehaving agent can claim | The master must know what each check may report; the list has to be kept in step with the modules crate; unknown or new checks need a rule |
| C. The master recomputes the severity itself from raw facts | The agent is not trusted at all | The agent would send raw facts instead of findings; the master would have to understand every check; the whole module design changes ([ADR-005](005-scan-modules-crate-and-rule-scans.md)) |
| D. Reject everything the master does not know | Strictest | Breaks a newer agent against an older master (today unknown fields and unknown checks keep working) |

## Criteria and how the options scored

| Criterion | A | B | C | D |
|-----------|---|---|---|---|
| Catches a wrong severity from a bug or a bad rule definition | no | yes | yes | yes |
| Agent and master can be on different versions | yes | yes, if unknown checks are handled (see open point) | no | no |
| Work to build | done | medium | very high | low |
| Stops a fully taken-over agent from lying | no | no (see below) | no (it can send false facts) | no |

## Decision

Option B, in two layers.

**Layer 1: structure (done).** Every request is checked by the master before it
is stored (`src/routes/api.rs`; [step 25](../phase-3-lunarscope-master/step-25-api-scan-result.md)):

| Check | Answer |
|-------|--------|
| API key valid, and `agent_id` is the agent that owns the key (checked before the body is read) | 401 |
| Body is valid JSON with the required fields; unknown extra fields are ignored | 400 |
| `severity` is exactly one of `Critical`, `High`, `Medium`, `Low`, `Pass` (`high` is refused) | 400 |
| Lengths: hostname at most 255, `scan_type` and `check_name` 1 to 128, description 1 to 4096, remediation at most 4096 | 400 |
| `timestamp` within 60 s of the master's clock, in either direction | 400 |
| Body at most 64 KiB | 413 |
| Same style checks on `scan-complete`, `inventory` and `update-failed` (list sizes, name lengths) | 400 / 413 |

**Layer 2: content (master 0.12.0, done).** Each check has a set of
severities it can legitimately report, and the master refuses a finding whose
severity is not in that set.

- **Built-in modules:** the modules crate (0.4.0) publishes every severity a module can report per check (`CheckSpec`, `check_spec`, `checks`; the master depends on the crate, [ADR-005](005-scan-modules-crate-and-rule-scans.md)), so the list lives next to the code that produces the findings and cannot drift from it. The modules' own tests check that findings stay within the spec. Example: `ssh_permit_root_login` may be High or Pass; Low is refused.
- **Rule scans:** the master holds the rule definition, so the expected severity is the one in the definition, or `Pass`, or `Low` when the agent could not do the test ([change 0.3.0](../phase-3-lunarscope-master/change-0.3.0-agent-management.md)). A check name that is not in the rule is refused.
- **`vuln_scan`:** only the master makes these findings, so findings with this scan type from an agent are refused.
- `Pass` is always allowed: a good check reports it.
- **Unknown check** (an agent with other modules, a newer agent than master, or the agent's own `<module>_crashed`): accepted with the structure checks only, because the master cannot judge it.
- **Answer:** 400 with the reason (for example `severity Low is not possible for ssh_scan/ssh_permit_root_login (possible: High, Pass)`), and a master log line.

## Consequences

Good:

- The answer to the mentor's question is yes: structure and content.
- A bug in a module, or a rule definition that no longer matches, shows up as a rejected finding in the agent's log instead of a wrong "Critical" in the e-mail report.
- Expected severities live in the modules crate, so adding a check means describing what it may report in the same file.

Bad, and accepted:

- **It does not defend against a fully taken-over agent.** `Pass` is always valid, so an attacker who owns the server can still report "all good". The server is lost in that case anyway (whoever controls the server can make the agent lie about that server anyway). The check protects against mistakes, version mix-ups and tampered definitions, and limits a bad agent to values the check could produce.
- More coupling between the master and the module list: a new check needs an entry for its severities; a mismatch rejects findings. Mutation checks and tests are needed for this ([unit and mutation report](../test-reports/test-report-unit-and-mutation.md) shows the method).
- The master does not recheck the facts behind a finding (option C).
- A rule scan whose severity was just changed: until the agent has the new definition (within a minute), its findings with the old severity are refused.
- Before 0.12.0 (until 2026-12-01) the master accepted any valid severity for any check.

## Evidence

- Structure: [step 25 `POST /api/scan-result`](../phase-3-lunarscope-master/step-25-api-scan-result.md) (field table, 60 s window, auth before the body), [step 26](../phase-3-lunarscope-master/step-26-api-key-validation.md), `MAX_*` constants and `validate()` in `lunarscope-master/src/routes/api.rs`, [step 33 end-to-end run](../phase-3-lunarscope-master/step-33-end-to-end-test.md); security measures S9 and S10 in [test-report-security](../test-reports/test-report-security.md).
- Mentor question and answer: [feedback-log.md](../feedback-log.md), Gianni 2026-11-05.
- Content check (0.12.0): [change 0.12.0](../phase-3-lunarscope-master/change-0.12.0-mentor-feedback-offline-resend-severity.md), section 3. Master 409 tests, modules 120 + 11, agent 82. Mutations S1 to S4 (and the offline and resend ones) all caught, 12 master/agent mutations in total; S3 (rule scan "could not check" Low refused) only after a test fix. Module spec mutations M1 to M9: dropping a severity 6/6 caught, adding one 1 of 3 caught (harmless: the master only becomes more lenient). Live test 2026-12-01: an agent with all 7 modules sent 18 real findings, all accepted; `POST /api/scan-result` with Low for `ssh_permit_root_login` got 400 with the reason and a master log line, High got 200.
- Research Document internship (V2.0): SQ4, section 5.4 (authentication and replay); SQ5, section 6.3 (`Severity` and `Finding`). The research does not discuss content validation.
