# Lunarscope user guide

**Date:** 2026-11-30
**Describes:** `lunarscope-master` 0.11.0 and `lunarscope-agent` 0.6.0. Two
parts are marked "(new in master 0.11.0)".

Lunarscope is a security scanner for small businesses. A small program (the
**agent**) runs on each Linux server. Once a day it checks the server and sends
what it found to one central server (the **master**). The master shows the
results on a web dashboard. See
[architecture-as-built.md](../architecture-as-built.md) for the technical
picture.

The screens say "server" and "check". The technical names are "agent" and
"scan". This guide uses both where it helps.

## For the administrator (installs and maintains Lunarscope)

| Guide | What it covers |
|-------|----------------|
| [1. Install the master](admin-1-install-master.md) | systemd service, HTTPS with Caddy, first user, password file, e-mail server file, backups, `add-user`, `reset-mfa`, all command-line options |
| [2. Add a server](admin-2-add-server.md) | "Add server", the one-time install command, what it does, removing and reconnecting a server |
| [3. Signed agent updates](admin-3-agent-updates.md) | `update-keygen`, `update-sign`, `--agent-binary`, Update / Update all, the "Update failed" and "stuck" statuses, Try again |
| [4. Rule scans](admin-4-rule-scans.md) | Your own checks, written as TOML, without a new agent release |
| [5. New in master 0.11.0](admin-5-new-in-0.11.0.md) | Rate limiting (429) and vulnerability lookup (`vuln_scan`, `--osv-url`) |

## For the daily user (owner or manager, no IT knowledge needed)

| Guide | What it covers |
|-------|----------------|
| [1. Log in, two-step login and the recovery key](user-1-login-and-mfa.md) | First login, authenticator app, the recovery-key PDF, lost phone |
| [2. Read the dashboard](user-2-dashboard.md) | Severities, tiles, "changed since the previous check", filters |
| [3. A server and how to fix a finding](user-3-server-and-fixing.md) | Server page, finding details, "What should you do?", Check now |
| [4. Reports](user-4-reports.md) | The report page, the security score, the PDF, the e-mail report on the Account page |
| [5. Account, language, time format and roles](user-5-account-and-roles.md) | Language, dark mode, time format, admin and read-only roles |

## Where the facts come from

Every command and option in this guide was compared with the code:
`lunarscope-master/src/main.rs` (usage text and argument parsing),
`lunarscope-agent/src/main.rs` (usage text), the install script in
`lunarscope-master/src/routes/install.rs`, the files in
`lunarscope-master/install/`, and the screen texts in `src/i18n.rs`. The change
documents in [building-phase](../README.md) explain why each part exists.
