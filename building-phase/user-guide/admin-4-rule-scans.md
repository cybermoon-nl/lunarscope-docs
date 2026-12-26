# Administrator 4: rule scans (your own checks)

**Date:** 2026-11-30 | **Master:** 0.10.0 | **Agent:** 0.5.2

A rule scan is a set of checks that you write as text (TOML) in the dashboard.
The agents run it without a new release. A rule scan can only use a fixed list
of test types, and none of them runs a command. So a rule scan cannot make an
agent run code ([change-0.3.0-agent-management.md](../phase-3-lunarscope-master/change-0.3.0-agent-management.md)).

## Where

Dashboard, **Scans**. The list shows the built-in scans and your own rule sets.
Press **New own rule set (advanced)**. Only admins can do this.

## The format

Saving sends the scan to every server that has it switched on. The form shows
this example:

```toml
name = "nginx_scan"
title = "Web server (nginx)"
description = "Checks the nginx configuration"

[[check]]
check_name = "nginx_server_tokens"
severity = "Low"
description = "nginx hides its version number (server_tokens off)"
remediation = "Set 'server_tokens off;' in the http block of /etc/nginx/nginx.conf and reload nginx"
title = "Web server keeps its version to itself"
problem = "Web server shows its version number"
why = "A visible version number tells attackers which known holes to try."
advice = "Ask whoever manages the web server to hide the version number."
test = { type = "file_contains", path = "/etc/nginx/nginx.conf", text = "server_tokens off" }

[[check]]
check_name = "nginx_running"
severity = "Medium"
description = "The nginx service is running"
remediation = "Run: sudo systemctl enable --now nginx"
test = { type = "service_active", service = "nginx" }
```

- `severity` is the severity when the test **fails**.
- `title`, `problem`, `why` and `advice` are plain words for the people who read
  the dashboard. They are only shown on the master. The agent never gets them.
  They can be one text or `{ nl = "...", en = "..." }`.
- A scan can have at most 100 checks.

## Test types

| Test | Fields | Passes when |
|------|--------|-------------|
| `file_exists` | `path` | the file exists |
| `file_contains` | `path`, `text` | the file contains the text |
| `config_value` | `path`, `key`, `value` | the setting has this value |
| `file_mode_max` | `path`, `mode` | the file permissions are at most this mode (for example `640`) |
| `service_active` | `service` | the systemd service is active |
| `package_installed` | `package` | the package is installed |

Add `expect = false` to `file_exists`, `file_contains`, `service_active` or
`package_installed` to turn it around (for example "telnetd is **not**
installed"). A test that cannot be done (for example a file the agent may not
read) gives **Low**, not a failure.

## Switch it on for a server

On the Servers page, "Change what is checked" for that server, switch the rule
scan on. Or tick it when you add a server.

## Delete

Delete on the Scans page. It is switched off on every server.

## Example

The script `scripts/demo-agents.sh` saves the rule scan `demo_baseline_scan`
(`/etc/shadow` at most 640, telnetd not installed, SSH `X11Forwarding no`). See
[demo-agents.md](../phase-3-lunarscope-master/demo-agents.md).
