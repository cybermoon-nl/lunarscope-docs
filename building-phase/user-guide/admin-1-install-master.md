# Administrator 1: install the master

**Date:** 2026-11-30 | **Master:** 0.11.0

The master is one program (`lunarscope-master`). It keeps its data in one SQLite
file and serves the dashboard and the agent API over plain HTTP on the local
machine. **Caddy** in front of it adds HTTPS (TLS 1.3). Agents only connect
outbound to the master. No port is opened on your servers
([architecture-as-built.md](../architecture-as-built.md), sections 2 and 5.3).

## What you need

- A Linux server with a public name (for example `lunarscope.example.nl`) and
  ports 80 and 443 open to the internet (for the Let's Encrypt certificate).
- The master binary. The binaries built on the development machine run on
  Ubuntu 24.04 and Debian 13. Older systems (for example Debian 12) are too old
  for the agent binary ([demo-version.md](../phase-3-lunarscope-master/demo-version.md)).
- Caddy.

## 1. User, folders and secrets

Run as root:

```bash
useradd --system --no-create-home --shell /usr/sbin/nologin lunarscope
install -d -m 750 -o root -g lunarscope /etc/lunarscope
install -m 755 lunarscope-master /usr/local/bin/lunarscope-master
```

The user command is the one from the agent step
([step-20](../phase-2-lunarscope-agent/step-20-systemd-unit.md)). The unit file
creates `/var/lib/lunarscope` by itself (`StateDirectory=lunarscope`).

### The password file (the first admin)

```bash
lunarscope-master hash-password
```

It asks for a new password twice (at least 12 characters) and prints a hash that
starts with `$argon2id$`. Put that one line in
`/etc/lunarscope/dashboard-password`:

```bash
sudo chown root:lunarscope /etc/lunarscope/dashboard-password
sudo chmod 640 /etc/lunarscope/dashboard-password
```

On the first start, when there are no users yet, the master turns this file
into the user `admin`. When there are users, the file is ignored
([change-0.4.0-user-accounts.md](../phase-3-lunarscope-master/change-0.4.0-user-accounts.md)).

### The admin token (optional)

Only needed to register agents by script (`POST /api/register-agent`). Normal
installs use "Add server" in the dashboard and do not need it.

```bash
openssl rand -hex 32 | sudo tee /etc/lunarscope/admin-token >/dev/null
sudo chown root:lunarscope /etc/lunarscope/admin-token
sudo chmod 640 /etc/lunarscope/admin-token
```

The master refuses a token shorter than 64 characters.

## 2. The systemd service

Copy `lunarscope-master.service` from the master repository to
`/etc/systemd/system/`. The unit runs as the user `lunarscope`, with strong
sandboxing (`ProtectSystem=strict`, a system call filter, no capabilities).
Its `ExecStart` is:

```text
/usr/local/bin/lunarscope-master --db /var/lib/lunarscope/master.db \
  --listen 127.0.0.1:3000 --admin-token-file /etc/lunarscope/admin-token \
  --password-file /etc/lunarscope/dashboard-password \
  --smtp-file /etc/lunarscope/smtp.toml
```

**Add two options before you start it.** The shipped unit does not have them,
but installing servers needs them:

- `--public-url https://lunarscope.example.nl`: the address that agents and
  install links use. Without it, install links use the Host header of the
  request, which behind Caddy is not what you want.
- `--agent-binary /usr/local/share/lunarscope/lunarscope-agent`: the agent
  program that the install command downloads. Without it, the install page
  says "The master was started without --agent-binary".

Then:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now lunarscope-master
curl http://127.0.0.1:3000/healthz        # {"status":"ok","version":"0.10.0"}
```

### All command-line options

From the usage text in `src/main.rs`. Nothing else is accepted.

| Option | Default | Meaning |
|--------|---------|---------|
| `--db <path>` | `/var/lib/lunarscope/master.db` | The database file |
| `--listen <address:port>` | `0.0.0.0:3000` | Where the master listens. In production use `127.0.0.1:3000` behind Caddy |
| `--admin-token-file <path>` | none | Token for `POST /api/register-agent`. Without it, that endpoint is off |
| `--password-file <path>` | none | Argon2 hash that becomes the user `admin` on the first start |
| `--agent-binary <path>` | none | Agent program for install links. A file `<path>.sig` next to it enables signed updates ([guide 3](admin-3-agent-updates.md)) |
| `--public-url <url>` | none | `http(s)://name`, no path. Used in install links |
| `--keep-days <days>` | 90 | History older than this is deleted every day. 0 keeps everything |
| `--backups <count>` | 7 | Daily backups to keep. 0 means no backups |
| `--backup-dir <path>` | `backups/` next to the database | Where the backups go |
| `--smtp-file <path>` | none | The mail server for the e-mail report (see below) |
| `--osv-url <url\|off>` | `https://api.osv.dev` | OSV.dev address for the vulnerability lookup ([guide 5](admin-5-new-in-0.11.0.md)). `off` turns the lookup off |
| `-h`, `--help` | | Shows the usage text |

Other commands:

| Command | What it does |
|---------|--------------|
| `lunarscope-master hash-password` | Makes a password hash (see above) |
| `lunarscope-master add-user <name> [--viewer] [--db <path>]` | Adds a dashboard user. Admin unless `--viewer` (read-only). Asks for the password |
| `lunarscope-master reset-mfa <name> [--db <path>]` | Turns off two-step login of a user |

## 3. HTTPS with Caddy

1. Install Caddy.
2. Copy `install/Caddyfile` from the master repository to
   `/etc/caddy/Caddyfile`. Replace `lunarscope.example.nl` with your name.
3. `sudo systemctl reload caddy`.

The Caddyfile proxies to `127.0.0.1:3000` (a test keeps it equal to the port in
the unit file, see
[fix-0.6.1-caddy-port.md](../phase-3-lunarscope-master/fix-0.6.1-caddy-port.md)),
accepts TLS 1.3 only, and adds the headers HSTS, `X-Frame-Options: DENY`,
`X-Content-Type-Options: nosniff` and `Referrer-Policy: same-origin`
([change-0.4.0-https-caddy.md](../phase-3-lunarscope-master/change-0.4.0-https-caddy.md)).

- **Public name:** Caddy gets a Let's Encrypt certificate by itself.
- **Internal name** (only in your own DNS): uncomment `issuer internal` in the
  Caddyfile. Then every agent machine and browser must trust Caddy's root
  certificate (`/var/lib/caddy/.local/share/caddy/pki/authorities/local/root.crt`).
  On Ubuntu: copy it to `/usr/local/share/ca-certificates/caddy.crt` and run
  `sudo update-ca-certificates`, before you run an install command.

Only Caddy's ports (80 and 443) should be open to the outside. The firewall
rule is up to you. The master itself listens on `127.0.0.1`.

## 4. E-mail: the `smtp.toml` file

The e-mail report needs a mail server. The server and its password are **only**
read from a file, never from the database or the dashboard
([change-0.8.0](../phase-3-lunarscope-master/change-0.8.0-email-server-only-in-file.md)).

```bash
sudo install -o root -g lunarscope -m 640 smtp.toml /etc/lunarscope/smtp.toml
sudo systemctl restart lunarscope-master
```

Start from `install/smtp.toml.example`. The fields:

| Field | Meaning |
|-------|---------|
| `host` | Name of the SMTP server |
| `port` | 587 with STARTTLS (most providers), 465 with TLS |
| `security` | `"starttls"`, `"tls"` or `"none"` (none only for a relay on the same machine or network) |
| `username`, `password` | Login. Leave both out for a relay without login |
| `from` | Sender, for example `Lunarscope <lunarscope@example.nl>`. Many providers only accept the address you log in with |

**Mode 640 is checked.** If other users can read the file, the master refuses
to start and tells you to run `chmod 640`. If the file does not exist, the
master starts without e-mail and logs a note. Never put this file in git: it is
in `.gitignore`, and the gitleaks rules in CI also catch it
([fix-0.8.0-secrets-out-of-git.md](../phase-3-lunarscope-master/fix-0.8.0-secrets-out-of-git.md)).

Each user switches on their own report on the Account page
([user guide 4](user-4-reports.md)). As admin you see everyone's report under
Settings, E-mail (read-only overview).

## 5. Users, two-step login and recovery

- **More users:** Settings, Users, or on the server
  `lunarscope-master add-user anne --viewer`. User names may use letters,
  digits, `.`, `_` and `-` (at most 64). Passwords need at least 12 characters.
- **Require two-step login for everyone:** Settings, Users, "Everyone has to
  use two-step login". Users without it are sent to their Account page.
- **A user lost their phone and the recovery key:** as admin press "Turn off
  two-step login" next to the user (Settings, Users). If the only admin is
  locked out, run on the master server:

  ```bash
  lunarscope-master reset-mfa admin
  ```

  Use `--db <path>` if the database is not in the default place. It works at
  once, also while the master runs, and writes the line "(command line)
  two-step login reset" to the activity log.
- **Lockout:** 5 wrong passwords within a minute lock only that address for a
  minute (behind Caddy the address comes from `X-Forwarded-For`). 100 in total
  lock everyone. The answer is 429 "Wait a minute"
  ([change-0.4.1](../phase-3-lunarscope-master/change-0.4.1-login-limit-per-address.md)).

## 6. Backups and history

Once a day (first one minute after the start) the master:

1. deletes history older than `--keep-days`;
2. makes a backup of the database with `VACUUM INTO`, named
   `master-YYYY-MM-DD.db`, and keeps the newest `--backups` of them.

This works while the master runs
([change-0.4.0-history-cleanup-backups.md](../phase-3-lunarscope-master/change-0.4.0-history-cleanup-backups.md)).
Copy the backup folder to another machine yourself. A backup on the same disk
does not help when the disk fails. To restore, stop the master, put a backup
file at the `--db` path and start it again.

## 7. Check that it works

- `https://your-name/healthz` answers `{"status":"ok", ...}`.
- Log in at `https://your-name/login` as `admin`.
- The start log (`journalctl -u lunarscope-master`) shows the version, the
  number of agents and users, the SMTP server (or a note) and the maintenance
  plan.

## Troubleshooting

| Symptom | Likely cause |
|---------|--------------|
| 502 from Caddy | The master is not running, or the port in the Caddyfile differs from `--listen` |
| Nobody can log in (no users yet) | Start with `--password-file`, or run `lunarscope-master add-user <name>` |
| Install page says no `--agent-binary` | Add the option to the unit and restart |
| Master does not start, mentions `chmod 640` | The SMTP file is readable by all users |
| Install links point at `127.0.0.1` | Add `--public-url` |
