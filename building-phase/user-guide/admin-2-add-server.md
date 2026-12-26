# Administrator 2: add a server

**Date:** 2026-11-30 | **Master:** 0.10.0 | **Agent:** 0.5.2

You add a server in the dashboard and run **one command** on it. The command
works once. There is no file to edit by hand.

Source: [change-0.3.0-agent-management.md](../phase-3-lunarscope-master/change-0.3.0-agent-management.md),
the install script in `lunarscope-master/src/routes/install.rs`.

## Before you start

- The master was started with `--agent-binary` and `--public-url`
  ([guide 1](admin-1-install-master.md)).
- The server runs Linux with systemd (tested on Ubuntu 24.04). You can log in
  on it as an administrator (root or `sudo`).
- The server can reach `https://<your master>` on port 443.

## Steps

1. In the dashboard open **Servers** and press **Add server**.
2. Fill in the **name of the server** (as you know it, for example `web-01`).
3. Choose **what should be checked**. All built-in checks are pre-checked:
   Remote login (SSH), Firewall, Software updates, Known vulnerabilities, Services, Accounts, File permissions,
   and Lunarscope itself. (Known vulnerabilities needs agent 0.6.0 or newer.) Your
   own rule scans are listed too. You can change this later without
   reinstalling.
4. Press **Next: get the connect command**.
5. Copy the command. It looks like this:

   ```bash
   curl -fsSL https://lunarscope.example.nl/install/<64 characters> | sudo bash
   ```

6. Log in on the server and paste it. Press Enter.

The command is valid for **one hour** and works **once**. Run again, it says
the link is unknown, already used or expired. Use "Reconnect server" on the
Servers page for a new one.

## What the command does

1. Stops if it is not run as root.
2. On Debian and Ubuntu, installs `ca-certificates` if missing (the agent needs
   it to check the master's certificate).
3. Downloads the agent from your master (`/downloads/lunarscope-agent`) and
   checks its SHA-256.
4. Creates the system user `lunarscope` and `/etc/lunarscope`.
5. Writes `/etc/lunarscope/config.toml` (owner `root:lunarscope`, mode 640).
   It holds `agent_id`, `api_key` and `master_url`. Nothing else: which checks
   run and when comes from the master.
6. Installs the program as `/usr/local/bin/lunarscope-agent` and the systemd
   service `lunarscope-agent`, and starts it.

If systemd is not running (for example in a container), the script says so and
prints the command to start the agent by hand.

## After the install

- The first results arrive within a few minutes. Until then the server shows
  as WAITING.
- Then the agent scans **once a day** at the time you set. The default is
  02:00 in the master's time zone. The agent talks to the master about once a
  minute, to pick up changes and "Check now" requests.
- The agent only accepts an `https://` master address. Plain `http://` is only
  accepted for `localhost` (testing).
- If the master is down, the agent keeps running and sends the results when the
  master is back ([step-18](../phase-2-lunarscope-agent/step-18-error-handling.md)).

## Change what is checked, and when

On the Servers page, per server:

- **Change what is checked:** switch checks on or off. A confirmation asks if
  you are sure. The server picks it up within a minute and checks right away.
  Results of a switched-off check are hidden.
- **Daily check at:** the time of day, 24-hour (`HH:MM`), in the time zone of
  Settings, General. Press Save. A note says "not saved yet" until you do.
- **Check now:** an extra check right away (within about a minute). **Check all
  servers now** does this for all.
- **Reconnect server:** makes a new connect command. Use it when the server
  was reinstalled or no longer reports. The old key stops working.
- **Remove server:** removes the server and all its results.

## Status of a server

| Status | Meaning |
|--------|---------|
| CRITICAL / WARNING / OK | The worst finding of the last check |
| WAITING | No results yet |
| "No contact for more than 25 hours" | The server did not check in for a day. Is it switched on? |

## Register by script (optional)

With `--admin-token-file`, `POST /api/register-agent` with
`Authorization: Bearer <admin token>` and body `{"hostname": "web-01"}`
answers 201 with `agent_id` and `api_key`
([step-27](../phase-3-lunarscope-master/step-27-register-agent.md)). The
install command is easier for normal use.

## Troubleshooting

| Symptom | What to check |
|---------|---------------|
| "run this as root" | Use `sudo bash`, as in the command |
| `UnknownIssuer` or a certificate error in the agent log | The server does not trust the master's certificate. With an internal Caddy CA, install its root certificate first ([guide 1](admin-1-install-master.md)) |
| "could not create HTTP client" and a hint about `ca-certificates` | Install the `ca-certificates` package ([fix-0.1.1](../phase-2-lunarscope-agent/fix-0.1.1-ca-certificates.md)) |
| Server stays WAITING | `journalctl -u lunarscope-agent` on the server. Is `master_url` right? Can it reach port 443? |
| Agent log: 401 | The key is not valid any more (server removed or reconnected). Use Reconnect server |
