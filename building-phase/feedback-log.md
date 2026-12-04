# Feedback log

Every piece of feedback received on the project, what was done with it, where
the evidence is, and whether it is finished. Written 2026-12-01 after the
portfolio feedback "you do still need to implement some of the feedback you got
from your mentor".

People:

- **Gianni** (Gianni Petropoulos): external mentor at AceSecure. Reviews every two weeks.
- **Marc**: teacher at Fontys.
- **Portfolio feedback 2026-12-01**: from the Fontys teacher, on the portfolio.

Status: **done** (finished and checked), **in progress** (being built now),
**open** (not started or waiting on Gijs). Nothing is in progress at the moment.

Where a row says "feedback text not kept", the exact words were not written
down anywhere in the repository; Gijs can add the original remark.

## Round 1: project plan, Marc, 2026-09-08

Source: the notes in `Feedback momentjes/Feedback projectplan` (8 September,
Dutch) and the version table of the Projectplan ("V2, 8 sep, handled Marc's
feedback"). The notes do not name the author; Marc is taken from the version table.

| # | Feedback (paraphrased) | What was done | Evidence | Status |
|---|------------------------|---------------|----------|--------|
| 1.1 | The weeks do not add up: week 17 (12 January) is the hand-in, the plan said week 20 | Phases and dates corrected: phase 5 (completion) ends 12 January | Projectplan V2, section 2.1 (project phases) | done |
| 1.2 | Say "report" instead of "PDF" (maybe also CSV) | The plan says "a report on a scheduled day". Built as a PDF report and an HTML e-mail; CSV was not built | Projectplan V2, section 1.3; [change 0.7.1 HTML mail](phase-3-lunarscope-master/change-0.7.1-html-mail.md) | done (CSV not built) |
| 1.3 | Also run the tests against other scanners to show it works | Quality test (same machine, Lynis and Lunarscope, compare results) is in the plan, section 2.1.1. It is **not** in the phase 4 test plan and has not been done | Projectplan V2, section 2.1.1; [test-plan-phase-4](test-reports/test-plan-phase-4.md) (no comparison part) | open |
| 1.4 | Risks: cut the lowest priority first; make a priority list in the first 4 weeks; certain items in Must | Prioritised checklist (high, medium, future) written in SQ1; risk table says "cut lowest priority features first" | Research Document V2.0, section 2.4; Projectplan V2, section 4.2 (risk 5) | done |
| 1.5 | Justify in the risk assessment what happens if the tech stack turns out unsuitable | Risk 6 with prevention (PoCs in phase 1) and fall-back (second ranked candidate) | Projectplan V2, section 4.2 (risk 6) | done |
| 1.6 | Put the research methods in a table, not a paragraph | Table per sub question and method (library, field, lab, showroom, workshop) | Projectplan V2, section 2.2 | done |
| 1.7 | "Configure and use" in the main question, "without IT expertise" instead of "limited"; no "dashboard" in SQ6 | Main question and SQ6 in the plan reworded. The Research Document V2.0 still words the main question as "without security expertise" and SQ6 as "vulnerability dashboard" | Projectplan V2, section 1.7; Research Document V2.0, sections 1.2, 1.3 | done in the plan; research wording differs (to align) |
| 1.8 | "Suitable" in SQ2 and SQ3 is vague: tie it to metrics in the research | SQ2 uses RAM, start time and wall time from a PoC; SQ3 uses binary size and idle RSS | Research Document V2.0, sections 3.3, 4.3; [ADR-001](decisions/001-rust-for-agent-and-master.md), [ADR-003](decisions/003-sqlite-database.md) | done |
| 1.9 | Keep the structure clean so multi tenancy stays possible later; things in "won't do" are not thrown away | Multi tenancy is listed as out of scope (not thrown away, not built). Whether the data model could take it later was not checked | Projectplan V2, section 1.4 (scope) | done as scope; not built |
| 1.10 | Anything vague must be supported, questions will come in the research | This log and the decision records | [decisions/](decisions/README.md) | done |

## Round 2: research document, Gianni, between 2026-09-30 and 2026-10-17

Source: version table of the Research Document ("V2.0, 17-10-2026, changed the
document to Gianni's feedback (5.1, 2.1.1, 1.3, SQ5)"). V0.4.2 was sent to him
on 2026-09-21 and V1.0 on 2026-09-30. The feedback text itself was not kept.

| # | Feedback | What was done | Evidence | Status |
|---|----------|---------------|----------|--------|
| 2.1 | Remarks on section 5.1 (protocol comparison) | Section 5.1 changed in V2.0 | Research Document V2.0, version table and section 5.1 | done (feedback text not kept) |
| 2.2 | Remarks on section 2.1.1 (CIS benchmark) | Section 2.1.1 changed in V2.0 | Research Document V2.0, section 2.1.1 | done (feedback text not kept) |
| 2.3 | Remarks on section 1.3 (sub questions overview) | Section 1.3 changed in V2.0 | Research Document V2.0, section 1.3 | done (feedback text not kept) |
| 2.4 | Remarks on SQ5 (modular architecture) | Chapter SQ5 changed in V2.0 | Research Document V2.0, chapter 6 | done (feedback text not kept) |

## Round 3: review of version 1, Gianni, 2026-11-05

The first release (master, agent and modules v0.1.0) was tagged on
2026-11-04. Gianni reviewed it the next day.

| # | Feedback | What was done | Evidence | Status |
|---|----------|---------------|----------|--------|
| 3.1 | "Does the master check the data only structurally, or also whether the content, for example the severity, is right?" | **Structure** (done since 0.1.0): API key and agent id, JSON, severity must be one of the five spellings, lengths, timestamp within 60 s, body at most 64 KiB. **Content** (master 0.12.0, 2026-12-01): the master checks that the severity fits the check. Built-in modules: the modules crate (0.4.0) publishes the possible severities per check (`CheckSpec`); a check the master does not know is accepted. Rule scans: the severity in the rule definition, `Pass`, or Low ("could not check"). `vuln_scan` findings from agents are refused. A wrong severity gets 400 with the reason and a master log line (live test: Low for `ssh_permit_root_login` refused, High accepted). Master 409 tests, modules 120 + 11, agent 82; 12 master/agent mutations all caught (S3 only after a test fix), plus module spec mutations | [change 0.12.0](phase-3-lunarscope-master/change-0.12.0-mentor-feedback-offline-resend-severity.md), section 3 and checks; [ADR-011](decisions/011-master-validates-findings.md); [step 25](phase-3-lunarscope-master/step-25-api-scan-result.md) | done (structure since 0.1.0, severity check in master 0.12.0) |
| 3.2 | "What happens if the agent cannot reach the master? Does it retry, hang, or stack results?" | **At startup:** the agent asks for its configuration and retries every 60 s until the master answers. **During a run:** it keeps its old configuration and keeps scanning on schedule (the configuration poll failure is logged). **A failed send** aborts that round; nothing is stacked or queued. The master keeps only the latest state per check, and the agent does not send "scan complete" after an aborted round, so nothing is wrongly marked fixed. **Gap (before agent 0.6.1):** the agent then waited for the next daily scan. **Agent 0.6.1 (2026-12-01):** after a round in which the master could not be reached, the agent scans and sends again after 300 s (5 minutes), until it works or the scheduled scan comes first. It does not resend after a 401 or rejected findings, nothing is stacked, and the scan schedule stays the same. Agent 82 tests; mutations A1 to A3 caught. A test run with the master stopped for 15 s showed the agent recovering without a restart. Live test 2026-12-01: master down at 10:10:40, back at 10:11:08, agent resent at 10:16 (18 findings accepted) | [change 0.12.0](phase-3-lunarscope-master/change-0.12.0-mentor-feedback-offline-resend-severity.md), section 2 and checks; [ADR-002](decisions/002-agent-pushes-to-master.md); [step 18 error handling](phase-2-lunarscope-agent/step-18-error-handling.md); [outage run](phase-2-lunarscope-agent/evidence/step-17-18-loop-with-master-outage.txt); [fix 0.3.0 stale findings](phase-3-lunarscope-master/fix-0.3.0-stale-findings.md) (safety rules); [live test E1](test-reports/test-report-live-and-end-to-end.md); `fetch_config_until_ok`, `cycle`, `resend_needed` and `wake_target` in `lunarscope-agent/src/main.rs` | done (explained; retry after 5 min in agent 0.6.1) |
| 3.3 | "The high level architecture looks good. With push you don't see when an agent is down." | Positive remark kept. Weak spot handled: agents poll their configuration every minute, so the master knows the last contact (`checked_in`). The existing "stale" status (no scan result for 25 hours) stays. New (master 0.12.0, 2026-12-01): a server is **offline** after 300 s (5 minutes) without a configuration poll, separate from stale. The dashboard shows a notice and a red dot, the Servers page an `OFFLINE` badge, and both pages "Last contact" (red when offline). Boundary and the three views covered by tests (mutations O1 to O4 caught). Live test: agent stopped, after 6 minutes the dashboard and Servers page showed it offline | [change 0.12.0](phase-3-lunarscope-master/change-0.12.0-mentor-feedback-offline-resend-severity.md), section 1 and checks; [ADR-002](decisions/002-agent-pushes-to-master.md); [change 0.5.0, third round, point 4](phase-3-lunarscope-master/change-0.5.0-ui-feedback.md) (poll every minute); [agent change 0.2.0](phase-2-lunarscope-agent/change-0.2.0-daily-scan-time.md) (25 h) | done (master 0.12.0) |

## Round 4: dashboard feedback, 2026-11-17

Source: [change 0.5.0 UI feedback](phase-3-lunarscope-master/change-0.5.0-ui-feedback.md).
It lists the feedback as "user, in Dutch" and does not name the person. Gijs
can add who gave it (tester, mentor or teacher). It came in three rounds on one
day plus later additions.

| # | Feedback | What was done | Evidence | Status |
|---|----------|---------------|----------|--------|
| 4.1 | First round, 10 points: new findings clickable, Agents tab renamed Servers, last and previous scan, scans as a list with a "Change scans" page and a confirmation, 24-hour time with an AM/PM option, "not saved yet" warning, findings per server, switches, Dutch by default | All 10 built in master 0.5.0 | [change 0.5.0](phase-3-lunarscope-master/change-0.5.0-ui-feedback.md), "The feedback, and what was done" | done |
| 4.2 | Second round, 5 points: tiles as filters, the "Change scans" switch did not go off, server filter in "since previous scan", report score 18/100 while every server is above 60, save warning on settings | Built. The switch bug was the browser's `window.confirm()` answering "no" silently: replaced by an own dialog. The score is now the average of the servers | same, "Second round of feedback" | done |
| 4.3 | Third round, 4 points: open findings clickable, Servers tile with a server picker, "and/or" filters, "Scan now" seemed not to work | Built. "Scan now" worked but the agent only asked every 5 minutes: agent 0.4.1 asks every minute, and the card shows "scan requested" | same, "Third round of feedback" | done |
| 4.4 | Later: problem titles that read as good ("Outdated login program removed" on a failed check), score per server, copy buttons, English rule texts, logo too small | Built | same, "Addition" | done |

## Round 5: notes, 2026-11-24

Source: `notes-24-11.txt` (Dutch, no author named): "also check the agent's own
configs and other things of the agents; maybe also check the master node;
pentest the agent and master."

| # | Feedback | What was done | Evidence | Status |
|---|----------|---------------|----------|--------|
| 5.1 | Check the agents' own configuration, and the master | Built the same day (the change document does not name the note as its reason): new module `lunarscope_scan`, 6 checks for the agent installation and 5 for the master (config file private, service not root, listens on localhost only, https proxy, secrets private, data private, ...) | [change 0.2.0 `lunarscope_scan`](phase-1-lunarscope-modules/change-0.2.0-lunarscope-scan.md) (2026-11-24) | done |
| 5.2 | Pentest the agent and the master | Own security tests and mutation checks are done. No independent penetration test yet; a test plan with empty result tables exists | [test-report-security](test-reports/test-report-security.md) (open point 2); [test-plan-phase-4](test-reports/test-plan-phase-4.md) part B | open |

## Round 6: portfolio feedback, 2026-12-01

| # | Feedback | What was done | Evidence | Status |
|---|----------|---------------|----------|--------|
| 6.1 | The reflection is missing | Not written. Gijs writes it himself | none yet | open (Gijs) |
| 6.2 | The structure of the portfolio | To be reworked by Gijs | none yet | open (Gijs) |
| 6.3 | Major decisions and choices are not well supported, "sometimes these still seem a little thin" | One decision record per major decision, with real alternatives, scoring tables with the research and PoC numbers, consequences and evidence; a list of where the support is still weak | [decisions/](decisions/README.md) (ADR-001 to ADR-011) | done (the 0.12.0 parts of ADR-002 and ADR-011 are "accepted, implemented in master 0.12.0 (2026-12-01)") |
| 6.4 | "You do still need to implement some of the feedback you got from your mentor" | Items 3.1, 3.2 and 3.3 above were the open ones from Gianni's review. Implemented and tested on 2026-12-01: offline status and severity check in master 0.12.0 (modules 0.4.0), send retry after 5 minutes in agent 0.6.1 | rows 3.1 to 3.3; [change 0.12.0](phase-3-lunarscope-master/change-0.12.0-mentor-feedback-offline-resend-severity.md); [ADR-002](decisions/002-agent-pushes-to-master.md), [ADR-011](decisions/011-master-validates-findings.md) | done for the mentor feedback; reflection and portfolio structure (6.1, 6.2) stay open for Gijs |

## Other checks that led to changes

Not feedback from a person, but the same pattern (found by a review, then
fixed and written down):

| Date | Review | What came out | Evidence |
|------|--------|---------------|----------|
| 2026-11-23 | Project plan checked against the code | Two items in scope were missing: "dashboard login with MFA" and "e-mailed reports on a schedule". Both built | [change 0.6.0](phase-3-lunarscope-master/change-0.6.0-mfa-email.md) |
| 2026-11-23 | Architecture as built checked against the design | Four inconsistencies found; three fixed (Caddy port, semgrep not blocking, CSRF) and one (no rate limit) in 0.11.0 | [architecture-as-built](architecture-as-built.md) section 8 |
| 2026-11-04 | Date check and full re-test | One finding (unclear error without `ca-certificates`), fixed in agent 0.1.1 | [retest-2026-11-04](retest-2026-11-04.md) |

## Still to ask for

- **Usability test with SMBs (week 18):** results will become new feedback; add a round when done ([test-plan-phase-4](test-reports/test-plan-phase-4.md), part C).
- **Gianni's remarks on the 2026-11-05 review after 0.12.0:** show him the offline status, the resend and the severity check and write his answer here.