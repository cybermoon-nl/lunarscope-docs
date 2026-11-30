# Test report: automated tests and mutation checks

**Date:** 2026-11-30
**Versions tested:** `lunarscope-master` 0.11.0, `lunarscope-agent` 0.6.0, `lunarscope-modules` 0.3.0 (now in `lunarscope-master/modules`; the agent depends on the git tag `modules-v0.3.0` of `lunarscope-master`). Counts first taken on 2026-11-30 for 0.10.0, updated the same day for 0.11.0
**Author:** documentation task, from the code and the change documents

## 1. Scope

- The automated Rust tests of the three components: shared modules (the scans),
  the agent, and the master.
- The **mutation checks** that were done by hand and written down in the
  building-phase documents. Each one puts a deliberate bug in the code, runs
  the tests and expects a failure.

Not in scope: live and end-to-end tests ([test-report-live-and-end-to-end.md](test-report-live-and-end-to-end.md)),
security measures ([test-report-security.md](test-report-security.md)).

## 2. Method

**Test counts.** On 2026-11-30 the command `cargo test --quiet` was run in
each component, and the lines `test result:` were read. Nothing was changed in
the repositories. The agent built without problems, so its count did not have to
be taken from the documents (its git dependency on `lunarscope-modules` could be
fetched).

**Mutation checks.** Each document lists "deliberate bug" and "caught by". The
numbers below were counted from those tables. A mutation is counted as:

- **Caught at once:** at least one test failed (or the test build failed) the
  first time.
- **Needed an extra test:** the mutation first "survived" (all tests passed).
  A test or assertion was added, the mutation was run again and caught.
- **Not caught by a test:** left as it is, with a reason.

The mutation checks are manual. No mutation-testing tool (such as
`cargo-mutants`) was used.

## 3. Results: test counts

Run on 2026-11-30:

| Component | Version | Tests | Result |
|-----------|---------|------:|--------|
| `lunarscope-master` | 0.11.0 | **403** | all passed |
| `lunarscope-master/modules` (`lunarscope-modules`) | 0.3.0 | **121** (113 unit + 8 integration) | all passed |
| `lunarscope-agent` | 0.6.0 | **80** | all passed |
| **Total** | | **604** | **0 failed** |

(The first run on 2026-11-30, for master 0.10.0, gave 385 + 66 + 78 = 529. The 0.11.0 numbers come from the main session after the build and are not a second run by this report.)

The 0.10.0 master and agent counts agreed with
[fix-0.10.0-stuck-agent-updates.md](../phase-3-lunarscope-master/fix-0.10.0-stuck-agent-updates.md)
(385 and 78). The modules count grew from 54 (first release) by 12 tests of `lunarscope_scan` ([change-0.2.0](../phase-1-lunarscope-modules/change-0.2.0-lunarscope-scan.md)) and by the three SQ1 modules (50 unit tests and 1 API test, [change-0.3.0-sq1-checks.md](../phase-1-lunarscope-modules/change-0.3.0-sq1-checks.md)), plus 4 tests of the package inventory for `vuln_scan` (`modules/src/inventory.rs`, [change-0.11.0](../phase-3-lunarscope-master/change-0.11.0-rate-limit-and-vulnerabilities.md)).

### How the numbers grew

| Component | Release / date | Tests | Source |
|-----------|----------------|------:|--------|
| modules | v0.1.0 (2026-10-17) | 54 (47 unit + 7 integration) | [retest-2026-11-04.md](../retest-2026-11-04.md) |
| agent | v0.1.0 | 33 | [retest-2026-11-04.md](../retest-2026-11-04.md) |
| agent | 0.2.0 (daily scan time) | 42 | [phase-2 testing.md](../phase-2-lunarscope-agent/testing.md) |
| agent | 0.4.0 (self-update) | 77 | [change-0.4.0-agent-self-update.md](../phase-3-lunarscope-master/change-0.4.0-agent-self-update.md) |
| agent | 0.5.2 | 78 | [fix-0.10.0](../phase-3-lunarscope-master/fix-0.10.0-stuck-agent-updates.md) |
| master | v0.1.0 (2026-11-04) | 132 | [retest-2026-11-04.md](../retest-2026-11-04.md) |
| master | 0.4.0 (self-update) | 269 | [change-0.4.0-agent-self-update.md](../phase-3-lunarscope-master/change-0.4.0-agent-self-update.md) |
| master | 0.4.1 | 273 | [change-0.4.1](../phase-3-lunarscope-master/change-0.4.1-login-limit-per-address.md) |
| master | 0.5.0 | 288 to 292 | [change-0.5.0](../phase-3-lunarscope-master/change-0.5.0-ui-feedback.md) |
| master | 0.6.1 | 366 | [fix-0.6.1-ci-runner](../phase-3-lunarscope-master/fix-0.6.1-ci-runner-and-dependencies.md) |
| master | 0.9.0 | 381 | [change-0.9.0](../phase-3-lunarscope-master/change-0.9.0-email-reports-per-user.md) |
| master | 0.10.0 | 385 | [fix-0.10.0](../phase-3-lunarscope-master/fix-0.10.0-stuck-agent-updates.md) |
| **All three** | 2026-11-04 | **219** | [retest-2026-11-04.md](../retest-2026-11-04.md) |
| master | 0.11.0 | 403 | [change-0.11.0](../phase-3-lunarscope-master/change-0.11.0-rate-limit-and-vulnerabilities.md) |
| modules | 0.3.0 | 121 | [change-0.3.0-sq1-checks](../phase-1-lunarscope-modules/change-0.3.0-sq1-checks.md) |
| agent | 0.6.0 | 80 | main session |
| **All three** | 2026-11-30 | **604** | this report |

### What the tests cover

| Component | Kind of tests | Examples (source) |
|-----------|---------------|-------------------|
| modules | Pure functions on fake file trees: parsing of `sshd_config` (first value wins, `Include`, `Match`), UFW state, `apt` output, the 11 Lunarscope self-checks. Integration tests use the public API | [phase-1 testing.md](../phase-1-lunarscope-modules/testing.md) |
| agent | Config parsing, scan loop with a panicking module, HTTP sender against a small real HTTP server in the test, scan-time schedule, signed updates (signature, hash, size, tampering), retry after a failed update | [phase-2 testing.md](../phase-2-lunarscope-agent/testing.md), [change-0.4.0-agent-self-update.md](../phase-3-lunarscope-master/change-0.4.0-agent-self-update.md) |
| master | Database and migrations (also against real data), API (auth, timestamp window, body limits), dashboard and pages through the router, HTML escaping, login, lockout, TOTP (RFC test vectors), CSRF, PDF and HTML mail content, schedules, i18n, Caddyfile port equal to the unit's port | per change document |

### Other automated checks (CI)

Every push runs: `cargo fmt --check`, `cargo clippy --all-targets --all-features -- -D warnings`,
`cargo test --locked`, `cargo audit`, `cargo deny check`, gitleaks and semgrep
([architecture-as-built.md](../architecture-as-built.md), section 6;
[security report](test-report-security.md)). The last recorded local run of
fmt and clippy was clean for all three repositories
([fix-0.10.0](../phase-3-lunarscope-master/fix-0.10.0-stuck-agent-updates.md)).
The CI workflows themselves can only run on GitHub (the self-hosted runner), so
this report did not run them.

## 4. Results: mutation checks

### 4.1 Per document

Total = number of mutations in the tables. "Extra" = needed an extra test or
assertion. "Not caught" = no test failed, with a reason.

| # | Document | Component | Total | Caught at once | Extra | Not caught |
|---|----------|-----------|------:|---------------:|------:|-----------:|
| 1 | [phase-1 testing.md](../phase-1-lunarscope-modules/testing.md) (includes steps 2, 3, 4, 8, 9) | modules | 17 | 16 | 1 | 0 |
| 2 | [change-0.2.0-lunarscope-scan.md](../phase-1-lunarscope-modules/change-0.2.0-lunarscope-scan.md) | modules | 9 | 9 | 0 | 0 |
| 3 | [phase-2 testing.md](../phase-2-lunarscope-agent/testing.md) (steps 12, 14, 15, 16) | agent | 9 | 9 | 0 | 0 |
| 4 | [fix-0.1.1-ca-certificates.md](../phase-2-lunarscope-agent/fix-0.1.1-ca-certificates.md) | agent | 2 | 2 (1 by a unit test, 1 by a run on bare Ubuntu) | 0 | 0 |
| 5 | [change-0.2.0-daily-scan-time.md](../phase-2-lunarscope-agent/change-0.2.0-daily-scan-time.md) | agent 7, master 2 | 9 | 9 | 0 | 0 |
| 6 | [change-0.4.0-agent-self-update.md](../phase-3-lunarscope-master/change-0.4.0-agent-self-update.md) | agent 9, master 7 | 16 | 14 | 2 (size limit; key passed to `try_update`) | 0 |
| 7 | [fix-0.10.0-stuck-agent-updates.md](../phase-3-lunarscope-master/fix-0.10.0-stuck-agent-updates.md) | master 7, agent 3 | 10 | 10 | 0 | 0 |
| 8 | Master steps 23 to 32 ([step-23](../phase-3-lunarscope-master/step-23-database-setup.md), [24](../phase-3-lunarscope-master/step-24-database-connection.md), [25](../phase-3-lunarscope-master/step-25-api-scan-result.md), [26](../phase-3-lunarscope-master/step-26-api-key-validation.md), [27](../phase-3-lunarscope-master/step-27-register-agent.md), [28](../phase-3-lunarscope-master/step-28-tera-templates.md), [29](../phase-3-lunarscope-master/step-29-dashboard-route.md), [30](../phase-3-lunarscope-master/step-30-server-detail.md), [31](../phase-3-lunarscope-master/step-31-htmx-refresh.md), [32](../phase-3-lunarscope-master/step-32-router-and-server.md)) | master | 60 | 59 | 0 | 1 (see 4.3) |
| 9 | [change-0.2.0-dashboard-login.md](../phase-3-lunarscope-master/change-0.2.0-dashboard-login.md) | master | 12 | 12 | 0 | 0 |
| 10 | [change-0.3.0-agent-management.md](../phase-3-lunarscope-master/change-0.3.0-agent-management.md) | master 12, agent 5 | 17 | 15 | 2 | 0 |
| 11 | [fix-0.3.0-stale-findings.md](../phase-3-lunarscope-master/fix-0.3.0-stale-findings.md) | master 5, agent 4 | 9 | 9 | 0 | 0 |
| 12 | [change-0.4.0-history-cleanup-backups.md](../phase-3-lunarscope-master/change-0.4.0-history-cleanup-backups.md) | master | 3 | 3 | 0 | 0 |
| 13 | [change-0.4.0-scan-now-install-link-health.md](../phase-3-lunarscope-master/change-0.4.0-scan-now-install-link-health.md) | master | 4 | 3 | 1 | 0 |
| 14 | [change-0.4.0-time-zone-settings.md](../phase-3-lunarscope-master/change-0.4.0-time-zone-settings.md) | master 3, agent 1 | 4 | 4 | 0 | 0 |
| 15 | [change-0.4.0-user-accounts.md](../phase-3-lunarscope-master/change-0.4.0-user-accounts.md) | master | 7 | 6 | 1 | 0 |
| 16 | [change-0.4.1-login-limit-per-address.md](../phase-3-lunarscope-master/change-0.4.1-login-limit-per-address.md) | master | 4 | 4 | 0 | 0 |
| 17 | [change-0.5.0-ui-feedback.md](../phase-3-lunarscope-master/change-0.5.0-ui-feedback.md) (13 tables) | master | 76 | 73 | 2 | 1 (see 4.3) |
| 18 | [change-0.6.0-mfa-email.md](../phase-3-lunarscope-master/change-0.6.0-mfa-email.md) | master | 17 | 17 | 0 | 0 |
| 19 | [change-0.6.1-mfa-recovery-key.md](../phase-3-lunarscope-master/change-0.6.1-mfa-recovery-key.md) (R5 not applied) | master | 11 | 10 | 1 | 0 |
| 20 | [change-0.6.1-csrf-tokens.md](../phase-3-lunarscope-master/change-0.6.1-csrf-tokens.md) | master | 10 | 9 | 1 | 0 |
| 21 | [fix-0.6.1-caddy-port.md](../phase-3-lunarscope-master/fix-0.6.1-caddy-port.md) | master | 1 | 1 | 0 | 0 |
| 22 | [change-0.7.0-smtp-config-file.md](../phase-3-lunarscope-master/change-0.7.0-smtp-config-file.md) | master | 4 | 3 | 1 | 0 |
| 23 | [change-0.7.1-html-mail.md](../phase-3-lunarscope-master/change-0.7.1-html-mail.md) | master | 7 | 6 | 1 | 0 |
| 24 | [change-0.8.0-email-server-only-in-file.md](../phase-3-lunarscope-master/change-0.8.0-email-server-only-in-file.md) | master | 6 | 4 | 2 | 0 |
| 25 | [change-0.9.0-email-reports-per-user.md](../phase-3-lunarscope-master/change-0.9.0-email-reports-per-user.md) | master | 8 | 7 | 1 | 0 |
| 26 | [change-0.11.0-rate-limit-and-vulnerabilities.md](../phase-3-lunarscope-master/change-0.11.0-rate-limit-and-vulnerabilities.md): rate limiting R1 to R5 | master | 5 | 5 | 0 | 0 |
| 27 | same: vulnerability lookup V1 to V7 (V2 only caught after reordering the test data) | master | 7 | 6 | 1 | 0 |
| 28 | same: update retry, configuration bump | master | 2 | 2 | 0 | 0 |
| 29 | [change-0.3.0-sq1-checks.md](../phase-1-lunarscope-modules/change-0.3.0-sq1-checks.md) (S4 needed an extra test) | modules | 21 | 20 | 1 | 0 |
| | **Total** | | **367** | **347** | **18** | **2** |

### 4.2 Per component

| Component | Mutations | Caught at once | Needed an extra test | Not caught |
|-----------|----------:|---------------:|---------------------:|-----------:|
| modules | 47 | 45 | 2 | 0 |
| agent | 40 | 37 | 3 | 0 |
| master | 280 | 265 | 13 | 2 |
| **All** | **367** | **347 (94.6 %)** | **18 (4.9 %)** | **2 (0.5 %)** |

After the extra tests, **365 of 367** mutations are caught by the test suite
(99.5 %). The two exceptions are explained next.

### 4.3 Mutations that needed extra tests, and the two that were not caught

Needed an extra test (18; the 16 older ones are listed, plus V2 of the vulnerability lookup and S4 of the SQ1 modules, see their documents). In each case the test suite was improved and the
mutation run again:

| Where | What first got through | Fix |
|-------|-----------------------|-----|
| modules (phase 1) | `Include` matches not sorted: the test passed because the file system happened to return files sorted | Added `expand_include_returns_sorted_matches_only` |
| agent (0.4.0) | No size limit on the update | Test case "too large" added |
| agent (0.4.0) | Offers that are not newer were downloaded: `try_update` read the key itself, so a test could not tell "not newer" from "no key" | `try_update` takes the key as a parameter |
| master and agent (0.3.0) | Master: the config contained other agents' scans. Agent: a rule scan listed twice ran twice | `each_agent_gets_only_its_own_scans`, `a_rule_scan_listed_twice_runs_once` |
| master (0.4.0 scan now) | "Scan now" not written to the audit log | Test also checks the audit log |
| master (0.4.0 users) | A deleted user keeps their sessions | `a_deleted_user_is_logged_out_at_once` |
| master (0.5.0) | Unknown servers kept in the filter | The "only unknown" case added |
| master (0.5.0 PDF) | No address next to the server name | Assertion added to `pdf_holds_the_whole_report` |
| master (0.6.1 recovery) | `recover` skipped the limiter check | `a_locked_address_cannot_use_the_recovery_key` |
| master (0.6.1 CSRF, M5) | CSRF token hashed without the prefix | `the_csrf_token_is_not_the_hash_the_sessions_are_stored_under` |
| master (0.7.0) | `from_form` ignored the SMTP file | `with_the_smtp_file_empty_server_fields_in_the_form_are_fine` |
| master (0.7.1) | Verdict colour always green | `the_verdict_box_has_the_colour_of_its_verdict` |
| master (0.8.0) | Two: skipped `email_no_file` check; migration 0011 also deleted `email_to` | An assertion; `migration_11_removes_the_smtp_server_but_keeps_the_pages_settings` |
| master (0.9.0) | Save stored for user 1 instead of the current user (the test helper always logged in as id 1) | A test with a second session |

Not caught (2):

1. **`busy_timeout` removed** ([step 24](../phase-3-lunarscope-master/step-24-database-connection.md)).
   sqlx's default is the same 5 seconds, so behaviour does not change. This is
   an "equivalent mutant". A test pins the value for the future.
2. **"Run:" prefix left in the command box, M7** ([change-0.5.0](../phase-3-lunarscope-master/change-0.5.0-ui-feedback.md)).
   No Rust test covers the JavaScript in `static/app.js`. It was only checked in
   the browser.

## 5. Conclusions

- All 604 automated tests pass. The suite grew from 219 (2026-11-04) to 604 in
  26 days, together with the features.
- Mutation checking found real gaps (18 times) and each one was closed with a
  test. This is the main evidence that the tests check behaviour and do not
  pass by accident.
- The security-relevant mutations (CSRF, MFA, signed updates, lockout, SMTP file
  permissions, API authentication) are all caught after the extra tests. See
  the [security report](test-report-security.md).
- Mutation coverage is not complete. It was done by hand, per change, and
  mostly on new code.

## 6. Open issues

| # | Issue | Suggestion |
|---|-------|------------|
| 1 | No mutation tool run over the whole code. Old code (for example `report_pdf.rs`, `i18n.rs`, parts of `email.rs`) was not mutation-checked | Run `cargo-mutants` once on the master and the agent, in a scratch copy |
| 2 | JavaScript (`app.js`) and CSS have no automated tests (M7 survived) | Add a small browser test, or move logic into Rust |
| 3 | Some behaviour needs a fake clock and is not unit-tested: the 10 minute re-check after a clock change and the `.max(next)` in the agent loop ([change-0.2.0-daily-scan-time.md](../phase-2-lunarscope-agent/change-0.2.0-daily-scan-time.md)) | Inject a clock |
| 4 | The 6 agent `sender` tests need a working HTTP client, so they fail on a system without `ca-certificates` ([retest-2026-11-04.md](../retest-2026-11-04.md)). This is expected, but CI images must have it | Keep `ca-certificates` in the CI image |
| 5 | Master test `every_file_in_templates_dir_is_embedded` needs the source folder at its compile-time path, so the test binary cannot be moved to another machine ([retest-2026-11-04.md](../retest-2026-11-04.md)) | Run tests in the checkout, as CI does |
| 6 | The vulnerability lookup is tested against a fake OSV.dev only; no real OSV.dev answer was used | See the live report, open issue 11 |
| 7 | The document for change 0.6.1 (recovery key) says "11 of 12 caught", but R5 was not applied. Counted here as 10 at once and 1 extra, out of 11 applied | Fix the sentence in that document |
