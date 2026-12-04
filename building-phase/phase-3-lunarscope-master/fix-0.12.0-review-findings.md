# Fix (master 0.12.0, agent 0.6.1): findings from the documentation review

Date: 2026-12-04.

Writing the master and agent documentation meant reading all the code
again. That turned up two real problems and a number of outdated texts.
Everything below goes into the same release as change 0.12.0.

## Real problems

### 1. `update-sign` could sign the wrong version (agent)

**Before:** without `--version`, `update-sign` signed under the version of
the program **doing the signing**, not of the binary being signed. For
example, an older agent signing a new 0.6.1 binary signed it as the older
version. Agents then refuse it as "not newer", and the dashboard shows
"stuck". With `--version` you could also sign any number you liked.

**Now (agent 0.6.1):** `update-sign` runs `<binary> --version` and signs the
version the binary reports itself (`update::binary_version`,
`update::sign_version`).
- A `--version` that doesn't match is refused: "the binary says it is
  version 0.6.1, not 9.9.9".
- `--version` is only needed for a file that can't report its version, such
  as a binary for another platform or a test file.
- Without a version from either source, signing is refused.

This also covers the earlier remark that the agent "does not check that
the downloaded binary reports that version". The signed version is now the
binary's own, so the check belongs at signing time, on the admin's machine.
The alternative was letting the agent run the downloaded file before
installing it. It doesn't do that, because `apply-update` runs as root.

### 2. A proxy without a master didn't count as "unreachable" (agent)

**Before:** the resend after 5 minutes (0.6.1) only happened after a
network error.
- In production the master sits behind Caddy. When the master is down or
  restarting, Caddy itself answers **502 Bad Gateway**.
- The agent counted that as "rejected by the master" and sent nothing
  again until the next daily scan. That is exactly the case Gianni asked
  about.

**Now:** 502, 503, 504 and 429 (rate limit) stop the round as
"unreachable", and the agent scans and sends again after 5 minutes.
- Other answers, such as 400, still count as rejected: they would be
  rejected again.
- A 401 is still not resent: that needs a new key.

## Outdated texts fixed

| Where | What was wrong | Now |
|-------|----------------|-----|
| master `src/main.rs`, route table above `fn app` | 9 routes missing (`/api/inventory`, `/api/update-failed`, `/report.pdf`, `/settings/users*`, `/settings/audit`, `/settings/updates*`, `/agents/scan-all`, `/login/mfa*`); everything marked "admin" | Complete and grouped (dashboard, settings, own account, login, agents). "User" or "admin" follows `viewer_may` |
| master `src/routes/login.rs` | `CodeForm` said "Body of `POST /login`" | `POST /login/mfa`, the code from the app |
| master `src/routes/dashboard.rs` | Stale threshold said "agent v0.2.0", nothing about offline | One missed daily scan; a server that is down shows up much sooner as offline |
| master `src/report_pdf.rs` | "A4, light" | Light or dark, following the PDF theme setting |
| master `src/db/queries.rs` | Migration 0003 calls `scan_time` UTC, but it is in the master's time zone (since v0.4.0) | Explained on `Agent::scan_time`. The migration itself can't be changed: sqlx keeps a checksum of applied migrations, and a changed file would stop every existing master from starting |
| modules `all_modules` | "The agent filters on `config.toml`" | The agent runs what the master switches on; the master uses the severity specs |
| agent `src/main.rs` | The doc comment of `cycle` sat above `struct Round` (since 0.6.1) | Back on `cycle`, with what `Round` means |
| agent `src/sender.rs` | The comments of `DOWNLOAD_TIMEOUT` and `MAX_CONFIG_BYTES` were swapped | Each above its own constant |
| master `README.md` | Only a title | What the master does, build and test, flags, production setup, layout, links to the docs |
| user guide, admin 3 | "The version defaults to the agent's own version… signing does not check" | The new `update-sign` behaviour |

## Checks

| Check | Result |
|-------|--------|
| Agent `cargo test` (against the local modules) | 85/85 (new: `the_signed_version_is_the_binarys_own`, `a_binary_reports_its_version`, `a_proxy_without_master_means_send_again_but_a_refusal_does_not`) |
| Master `cargo test`, modules `cargo test` | 409/409, 120 + 11 |
| fmt and clippy `-D warnings` (all three) | clean |
| Mutation: drop 502 from the "unreachable" answers | caught |
| Mutation: accept any `--version` | caught |
| Live: `update-sign` on a release build of agent 0.6.1 | without `--version`: `.sig` with `"version": "0.6.1"`. `--version 9.9.9`: refused with the reason, exit 1. A file that isn't a binary: refused, asks for `--version` |
