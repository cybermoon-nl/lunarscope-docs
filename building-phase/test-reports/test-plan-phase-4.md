# Test plan and result templates: phase 4

**Date:** 2026-11-30 (plan). Results are still empty.
**Covers:** the tests that are still to do: performance, security, and usability with SMBs (week 18)
**Version under test:** to fill in (`lunarscope-master` 0.11.0 and `lunarscope-agent` 0.6.0)

## 1. Scope

Three tests that were not done in the building phase. Each part has the same
structure: **goal, setup, steps, measurements, results table, conclusions, open
issues**. Fill in the tables when the test is done. Do not delete a row that
failed.

| Part | Question | When | Who |
|------|----------|------|-----|
| A. Performance | Does it stay fast and small with many servers and 90 days of history? | before week 18 | to fill in |
| B. Security | Can an attacker, who is not one of the builders, break a protection? | before week 18 | to fill in |
| C. Usability with SMBs | Can a non-technical owner install it, read it and fix a finding without help? | week 18 | to fill in |

What is already known, and where it is written, is in the other reports:
[unit and mutation](test-report-unit-and-mutation.md),
[live and end to end](test-report-live-and-end-to-end.md),
[security](test-report-security.md).

## 2. Common method

- **A written record per run:** date, version of master and agent (`/healthz`
  shows the master version, `lunarscope-agent --version` the agent), the
  machine (CPU, RAM, OS), and who did it.
- **A separate environment.** Use a test master with a fresh database (as in the
  earlier tests) or a copy of the demo server. Never the real service on port
  3030, and never a customer's data. Use sample data only.
- **Throwaway keys and passwords.** Remove test masters, containers and users
  afterwards.
- **Evidence:** keep logs, screenshots or recordings in `evidence/` next to the
  report, as the earlier documents do.
- **A finding is a defect if** a requirement is not met (see the target in each
  table). Give each defect an id (P-1, S-1, U-1), a severity (Critical, High,
  Medium, Low), and an owner.

---

## Part A. Performance test

### A.1 Goals

1. Show how much CPU, memory and network the **agent** uses on a server.
2. Show how the **master** behaves with 10, 50, 100 and 250 agents: response
   time of the dashboard and the API, CPU, memory, database size.
3. Show that the 90-day history, the daily backup and the cleanup do not make
   the master slow.
4. Find the number of agents at which one small VPS is not enough.

### A.2 What is already known (baseline from the building phase)

| Measure | Value | Source |
|---------|-------|--------|
| Agent binary | 3.2 MB (release, `opt-level = "s"`, LTO, stripped) | [step-19](../phase-2-lunarscope-agent/step-19-release-build.md) |
| Agent memory, running | about 4.5 MB RSS | [step-19](../phase-2-lunarscope-agent/step-19-release-build.md) |
| Agent cycle, with `package_scan` | 1.3 s; almost all is `apt-get -s` (peak 103 MB including the child) | [step-19](../phase-2-lunarscope-agent/step-19-release-build.md) |
| Agent cycle, without `package_scan` | 9 ms | [step-19](../phase-2-lunarscope-agent/step-19-release-build.md) |
| Master binary | about 14.6 MB (0.6.1) | [architecture-as-built](../architecture-as-built.md) |
| Master memory, 1 agent | 8.8 MB RSS, 19 threads | [step-33](../phase-3-lunarscope-master/step-33-end-to-end-test.md) |
| Dashboard fragment refresh | 1,121 bytes against 3,193 for the full page (4 findings) | [step-31](../phase-3-lunarscope-master/step-31-htmx-refresh.md) |

Per agent the master gets, per day: about one request per finding (5 to 10),
one `scan-complete` per scan, and a configuration request about once a minute
(1,440 per day).

### A.3 Setup

| Item | To fill in |
|------|------------|
| Master machine | for example a VPS with 1 vCPU / 2 GB, 2 vCPU / 4 GB |
| Master version and options | `--keep-days 90 --backups 7` (defaults) |
| Agent simulator | a script (to be written) that registers N agents with `POST /api/register-agent` and sends findings and polls like a real agent. A few real agents in containers (`scripts/demo-agents.sh`) next to the simulated ones |
| Load tool for the dashboard | for example `wrk`, `hey` or `k6` (suggestion, pick one) |
| Network | same data centre, then over the internet through Caddy with TLS |
| Data | 90 days of generated history for the 100 and 250 agent runs |

### A.4 Steps

1. Record the idle master: memory, CPU, database size, with 0 agents.
2. Agent on a real server: run `scripts/measure.sh <config.toml> [binary] [runs]`
   on Ubuntu 24.04, with and without `package_scan`. Record size, `--once`
   time, peak memory and RSS.
3. Add simulated agents in steps (10, 50, 100, 250). At each step let it run for
   one hour (configuration polls) and through at least one scan wave (all agents
   at the same scan time, the worst case, and spread over a day).
4. During each step: record CPU, memory, open connections, error rates, the
   response time of `GET /`, `GET /server/{id}` and `POST /api/scan-result`
   (median, 95th and 99th percentile).
5. Open the dashboard in a browser during the scan wave. Does the 30 second
   refresh keep up?
6. Fill the database with 90 days of history for 100 agents. Record the
   database size, the time of the daily cleanup and of the backup
   (`VACUUM INTO`), and whether requests slow down while they run.
7. Repeat the dashboard and API load after the history is in.
8. Restart the master with 250 agents: time until it answers `/healthz` and until
   the first agent result is accepted.
9. (New in master 0.11.0) Send a burst of requests from one address and check
   that normal agents are not limited. Limits to test: 1000 burst and 5 per
   second per agent; 20 failed keys per 10 minutes per address; 10 downloads,
   then 1 per minute. The master must stay up.
10. (New in master 0.11.0) `vuln_scan` is on by default. Send `POST
    /api/inventory` for 10, then 100 servers. Record the time for the lookup
    (one at a time, 7-day cache), the traffic to OSV.dev and the master's
    memory. Also run with `--osv-url off`.

### A.5 Measurements

| Measure | Unit | Target (proposal, adjust before the test) |
|---------|------|-------------------------------------------|
| Agent RSS | MB | at most 10 |
| Agent CPU over a day | % of one core | under 1 |
| Agent `--once` time without `package_scan` | ms | under 100 |
| Master RSS per 100 agents | MB | to measure |
| `GET /` median / p95 | ms | under 200 / under 500 with 100 agents |
| `POST /api/scan-result` p95 | ms | under 200 |
| Failed requests | % | 0 |
| Database size after 90 days, 100 agents | MB | to measure |
| Backup time | s | under 60 |
| Restart time | s | under 10 |

### A.6 Results (fill in)

Date: ........ Tester: ........ Master version: ........ Machine: ........

| # | Test | Agents | Result | Target met? | Evidence |
|---|------|-------:|--------|:-----------:|----------|
| P-01 | Idle master | 0 | | | |
| P-02 | Agent on a real server, with `package_scan` | 1 | | | |
| P-03 | Agent on a real server, without `package_scan` | 1 | | | |
| P-04 | Steady load, 1 hour | 10 | | | |
| P-05 | Steady load, 1 hour | 50 | | | |
| P-06 | Steady load, 1 hour | 100 | | | |
| P-07 | Steady load, 1 hour | 250 | | | |
| P-08 | Scan wave (all agents at once) | 100 | | | |
| P-09 | Dashboard under load | 100 | | | |
| P-10 | 90 days of history: size, cleanup, backup | 100 | | | |
| P-11 | Restart | 250 | | | |
| P-12 | Burst from one address (rate limiting, 0.11.0) | | | | |
| P-13 | `vuln_scan` on many servers (0.11.0) | 10 / 100 | | | |

### A.7 Conclusions (fill in)

- Largest number of agents that met all targets: ........
- The limit is caused by: ........
- Advice for the sizing of a VPS: ........

### A.8 Open issues (fill in)

| Id | Defect or question | Severity | Owner | Status |
|----|--------------------|----------|-------|--------|
| | | | | |

---

## Part B. Security test

### B.1 Goals

1. Check, as an outsider would, that the protections in the
   [security report](test-report-security.md) really hold.
2. Close the open points of that report: rate limiting, outbound lookups, and
   the things only an independent tester sees.
3. Produce a list of defects with severity and advice.

### B.2 Rules

- Test only your own test master and test servers (or the demo server, with
  permission from the owner). Never test a server you do not own.
- Do not attack the real dev service or the demo's customers.
- Use throwaway keys. Report secrets that leak, then rotate them.
- Written permission of the project owner before the test starts.

### B.3 Setup

| Item | To fill in |
|------|------------|
| Target | test master behind Caddy with HTTPS, 2 or more agents in containers, one admin, one read-only user |
| Attacker machine | to fill in |
| Tools (suggestions, pick what is available) | OWASP ZAP or Burp Community (web), `testssl.sh` (TLS), `nmap` (ports), `curl` and a small script (API), `gitleaks` and `trufflehog` (secrets), `cargo audit`, `cargo deny` |
| Source access | Grey box: the tester may read the code and the docs |

### B.4 Steps and checks

Tick each check and note the result in the table.

**1. Authentication and sessions**

- Log in with wrong passwords from one address: locked after 5 per minute?
  Does a second address still work? Can `X-Forwarded-For` be faked from
  outside?
- Password guessing speed with and without two-step login.
- Two-step login: reuse of a code, a code from the previous or next step, 5
  wrong codes, the "Lost your phone" path, and the recovery PDF download without
  a code after 10 minutes.
- Session cookie flags, session after logout and after a user is deleted,
  fixation, a session on another address.
- Password reset by an admin: is the old session ended?

**2. Authorization**

- Read-only user against every admin URL and POST (the table of routes in
  `src/main.rs`).
- A user against another user's e-mail report and Account.
- An agent key against another agent's data, against dashboard routes, against
  `/api/register-agent`.

**3. Web attacks**

- CSRF: a forged POST without and with an old token, for every form.
- XSS: hostnames, check names, rule scan text, descriptions, PDF and mail
  content with `<script>` and attribute breakouts.
- SQL injection in every parameter (filters, `?server=`, `?severity=`, search).
- Open redirect (`/lang/{code}`, the referer), path traversal in
  `/downloads/...` and `/static/...`.
- Header check (HSTS, framing, `nosniff`, `Referrer-Policy`, cache headers).

**4. Agent API**

- Missing, wrong and old keys; timestamps outside 60 seconds; replay of a
  captured request.
- Body of 64 KiB and more, bad JSON, huge numbers, control characters.
- **(New in master 0.11.0) Rate limiting:** many requests from one agent,
  many requests from one address, many failed keys. Expect 429. Does a normal
  agent stay unaffected? Can the limit be avoided with another header?
- `POST /api/update-failed`: text length, control characters, only stored while
  an update is requested.

**5. Updates and install**

- Update with a binary signed by another key, an older version, a modified
  binary, a `.sig` for another binary, a huge file, a slow download.
- Try to make `apply-update` install something from the state folder as the
  agent user (swap the staged file).
- Install link: use twice, after one hour, guess tokens, read a link in the
  logs.
- Rule scans: try paths with `..`, option-like names, long texts, to make an
  agent run a command.

**6. Transport**

- `testssl.sh` or similar: only TLS 1.3, certificate chain, HSTS.
- Agent against a wrong certificate and against a downgrade.
- Open ports on the master server with `nmap` (only 22, 80, 443 expected; the
  master's port 3000 not reachable from outside).

**7. Secrets and installation**

- Run `lunarscope_scan` on the master server and an agent server. Loosen file
  modes and the service user. Do the checks report it?
- Search all repos and the demo folder for secrets (gitleaks, full history).
- SMTP file mode 644: does the master refuse to start?

**8. Dependencies**

- `cargo audit` and `cargo deny check` locally on all three repos, with
  `--locked`. List new advisories.

**9. (New in master 0.11.0) Vulnerability lookup**

- The master's request to osv.dev: timeouts, a slow or failing osv.dev, a huge
  package list from an agent, odd package names, an answer with unexpected
  content.
- What leaves the network (package names and versions) and nothing else?
- Can an agent make the master contact another address (SSRF)?

### B.5 Measurements

For every check: pass, fail, or not applicable. For every defect: id, short
description, how to repeat it, severity, advice.

### B.6 Results (fill in)

Date: ........ Tester: ........ Master version: ........ Target: ........

| # | Area | Check | Result (Pass / Fail / N/A) | Defect id | Evidence |
|---|------|-------|:--------------------------:|-----------|----------|
| S-01 | Authentication | Lockout per address | | | |
| S-02 | Authentication | `X-Forwarded-For` cannot be faked from outside | | | |
| S-03 | Authentication | Two-step login: code reuse, wrong codes | | | |
| S-04 | Authentication | Recovery key and PDF window | | | |
| S-05 | Sessions | Cookie flags, logout, deleted user | | | |
| S-06 | Authorization | Read-only user on admin routes | | | |
| S-07 | Authorization | Agent key on other agents and routes | | | |
| S-08 | Web | CSRF on every form | | | |
| S-09 | Web | XSS (hostname, rule text, PDF, mail) | | | |
| S-10 | Web | SQL injection | | | |
| S-11 | Web | Open redirect, path traversal | | | |
| S-12 | Web | Security headers | | | |
| S-13 | Agent API | Keys, timestamp, replay, body size | | | |
| S-14 | Agent API | Rate limiting, 429 (0.11.0) | | | |
| S-15 | Updates | Wrong key, old version, modified file, swapped staged file | | | |
| S-16 | Install | One-time link, expiry | | | |
| S-17 | Rule scans | No way to run a command | | | |
| S-18 | Transport | TLS 1.3 only, certificate, downgrade | | | |
| S-19 | Network | Open ports | | | |
| S-20 | Secrets | `lunarscope_scan` finds loose installs | | | |
| S-21 | Secrets | Full-history secret scan | | | |
| S-22 | Secrets | SMTP file mode refused | | | |
| S-23 | Dependencies | `cargo audit`, `cargo deny` | | | |
| S-24 | Vulnerability lookup | Outbound request, osv.dev failure, SSRF (0.11.0) | | | |

### B.7 Conclusions (fill in)

- Number of defects per severity: Critical ..., High ..., Medium ..., Low ...
- Is any Critical or High defect open? ........
- The protections that held without findings: ........

### B.8 Open issues (fill in)

| Id | Defect | Severity | How to repeat | Advice | Owner | Status |
|----|--------|----------|---------------|--------|-------|--------|
| | | | | | | |

---

## Part C. Usability test with SMBs (week 18)

### C.1 Goals

1. Find out whether a non-technical owner of a small business can use
   Lunarscope: log in, understand the dashboard, find what is urgent, and know
   what to do about it.
2. Find the places where people hesitate, make mistakes or misread the words.
3. Get a score that can be compared later (System Usability Scale, SUS).
4. Ask whether they would use it, and what it is worth to them.

### C.2 Participants

| Item | Plan |
|------|------|
| Number | 5 to 8 people from small businesses (up to 50 staff). 5 finds most problems |
| Who | The person who decides about IT security or takes care of the IT: an owner, an office manager, or an outsourced IT contact |
| Mix | At least two with no IT background, at least one who manages servers |
| Recruiting | The companies that were asked for a letter of intent (see [demo-version.md](../phase-3-lunarscope-master/demo-version.md)), plus others |
| Language | Dutch by default (the interface is Dutch first), English on request |

### C.3 Setup

- Use the **demo** (`lunarscope-demo`), with the four sample servers from
  `demo-agents.sh` (web-01, db-01, legacy-01, dev-01), and a banner that says
  demo. Sample data only, never real customer data.
- One read-only account and one admin account per session, new for each
  participant, or the same with reset data.
- A laptop (and, if they want, their own phone), a quiet room or a video call,
  a screen recording with permission.
- Two persons from the team: one **facilitator** who speaks, one **observer** who
  writes. The facilitator does not help, only asks "what are you thinking?".
- Session of about 45 minutes: 5 minutes welcome and consent, 5 minutes
  background questions, 25 minutes tasks, 10 minutes questions and SUS.
- Consent: tell them what is recorded and why, that it is the product that is
  tested and not them, and that they can stop at any time. Keep names out of the
  report (use P1, P2, ...).

### C.4 Tasks

Read each task as a situation. Do not use the names of the buttons.

| # | Task (what the participant is asked) | Success looks like |
|---|--------------------------------------|--------------------|
| T1 | "Log in with this user name and password." | Logged in without help |
| T2 | "Make your login safer with an app on your phone." (two-step login) | Turned on, recovery key downloaded |
| T3 | "How safe are your servers right now? Tell me in your own words." | Names the score or verdict, and the worst server |
| T4 | "Is there anything you must do today?" | Finds the Critical or High findings |
| T5 | "What changed since the last check?" | Uses "Changed since the previous check" |
| T6 | "Look at server legacy-01. What is wrong, and what would you tell your IT person?" | Opens the finding, finds "What should you do?" |
| T7 | "Your IT person says he fixed it. Check it now." | Uses Check now (admin account) and finds the result |
| T8 | "Make a report you can show to your boss." | Finds the Report page and the PDF |
| T9 | "Get this report by e-mail every Monday." | Sets up the e-mail report on the Account page |
| T10 | "Change the language and the time to 24 hours." | Language switch; knows that the time format is an admin setting |
| T11 (admin, if time allows) | "Add a new server called mail-01." | Gets to the install command and understands what to do with it |
| T12 (admin, if time allows) | "Update all servers to the newest version." | Finds Settings, Lunarscope updates; reads statuses |

### C.5 Measurements

| Measure | How | Target (proposal) |
|---------|-----|-------------------|
| Task success | Done without help / with a hint / failed | at least 80 percent without help on T1 to T9 |
| Time on task | Seconds from reading the task until done | to measure |
| Errors | Wrong clicks, going back, misreading | to count |
| Understanding | T3 and T4 answered in the owner's own words and correct | at least 4 of 5 |
| SUS | 10 questions, 1 to 5, score 0 to 100 | at least 68 (average); aim for 80 |
| Words | Terms they did not understand (for example "severity", "agent", "MFA") | list |
| Single ease question | After each task: how easy was it, 1 to 7 | at least 5.5 |
| Intention | "Would you use this?", "What would you pay?", "What is missing?" | notes |
| Observations | Quotes, moments of hesitation, workarounds | notes |

### C.6 Results (fill in)

Date: ........ Facilitator: ........ Observer: ........ Version: ........

**Participants**

| Id | Business type and size | Role | IT knowledge (none / some / expert) | Device | Language |
|----|------------------------|------|-------------------------------------|--------|----------|
| P1 | | | | | |
| P2 | | | | | |
| P3 | | | | | |
| P4 | | | | | |
| P5 | | | | | |

**Task results** (S = success without help, H = with a hint, F = failed; time in seconds; SEQ 1 to 7)

| Task | P1 | P2 | P3 | P4 | P5 | Success rate | Median time | Mean SEQ |
|------|----|----|----|----|----|-------------:|------------:|---------:|
| T1 Log in | | | | | | | | |
| T2 Two-step login | | | | | | | | |
| T3 Overall state | | | | | | | | |
| T4 What is urgent | | | | | | | | |
| T5 What changed | | | | | | | | |
| T6 A server and its fix | | | | | | | | |
| T7 Check now | | | | | | | | |
| T8 Report and PDF | | | | | | | | |
| T9 E-mail report | | | | | | | | |
| T10 Language and time | | | | | | | | |
| T11 Add a server | | | | | | | | |
| T12 Update all | | | | | | | | |

**SUS**

| Participant | Score (0 to 100) |
|-------------|-----------------:|
| P1 | |
| P2 | |
| P3 | |
| P4 | |
| P5 | |
| **Mean** | |

**Problems found** (give each a severity: 1 blocks the task, 2 slows it, 3 small)

| Id | Where | What happened | Participants | Severity | Idea to fix |
|----|-------|---------------|--------------|:--------:|-------------|
| U-1 | | | | | |
| U-2 | | | | | |

**Interest**

| Participant | Would use it? | What is it worth? | What is missing? |
|-------------|---------------|-------------------|------------------|
| P1 | | | |

### C.7 Conclusions (fill in)

- Can a non-technical owner use Lunarscope without help? ........
- The three biggest problems: ........
- Words to change: ........
- What to build or change before the hand-in: ........

### C.8 Open issues (fill in)

| Id | Question or defect | Severity | Owner | Status |
|----|--------------------|----------|-------|--------|
| | | | | |

---

## 3. After the tests

1. Copy each filled-in part into its own report file in this folder, with
   the same headings as the other reports (date, scope, method, results,
   conclusions, open issues), for example `test-report-performance.md`,
   `test-report-security-phase-4.md`, `test-report-usability.md`.
2. Add the defects to the backlog and link them from the report.
3. Update the open issues in [test-report-security.md](test-report-security.md)
   and [test-report-live-and-end-to-end.md](test-report-live-and-end-to-end.md)
   (issues 5 and 6 of the live report are closed by Parts A and C).
4. Add the new reports to [README.md](README.md) and to the building-phase
   [README](../README.md).
