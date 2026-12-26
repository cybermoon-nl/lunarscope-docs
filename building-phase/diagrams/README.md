# As-built architecture diagrams

draw.io files (plain, uncompressed XML) describing Lunarscope as built
(master 0.11.0, agent 0.6.0, modules 0.3.0, checked against the code and
`../architecture-as-built.md`). The design-phase originals in
`Architecture desing phase/` and `Research fase/` are unchanged.

Colours: white = as in the design, light blue = new or changed in the
building phase, yellow with dashed border = added in 0.11.0 (rate
limiting on the agent API and the OSV vulnerability lookup).

| File | Design version | What changed |
|------|----------------|--------------|
| `architecture-overview-as-built.drawio` | `architecture-overview.drawio` | Caddy (TLS 1.3, Let's Encrypt, headers) in front of the master, which listens on 127.0.0.1:3000 (plain HTTP). Agents poll `GET /api/agent-config` every 60 s and use `/api/scan-result`, `/api/scan-complete`, `/api/update-failed`, `/downloads/lunarscope-agent` (signed self-update, exit 75, apply-update). Master: SHA-256 API key hash, sessions + CSRF + Argon2id + TOTP MFA, PDF reports, per-user e-mail reports via SMTP (`/etc/lunarscope/smtp.toml`), audit log, retention and daily backups. Dashboard still HTMX/server-side rendered. 0.11.0: rate limiting (token buckets, 429 + Retry-After), `POST /api/inventory` (202/204), api.osv.dev (only the master connects, `--osv-url`). Tera/12 MB/17 MB RSS labels dropped (binary is now about 14.6 MB). |
| `database-datamodel-as-built.drawio` | `database-datamodel.drawio` | 2 tables became 10 (migrations 0001 to 0013), plus 3 from 0015: `agents` (many added columns: scan_time, config_version, checked_in, agent_version, update_* fields, last_address, ...), `scan_results` (history), `latest_results`, `scans`, `agent_scans`, `install_tokens`, `users` (+TOTP), `email_reports`, `audit_log`, `settings`. Hash instead of plain api_key. 0.11.0 (migration 0015): `inventories`, `agent_packages`, `osv_vulns` (OSV record cache, 7 days); scans table now also holds the 0014/0015 scans. |
| `deployment-diagram-as-built.drawio` | `deployment-diagram.drawio` | Caddy and master as two systemd services on the VPS; master on 127.0.0.1:3000; files in `/etc/lunarscope` (smtp.toml, admin-token, dashboard-password), SQLite database and backups, signed agent binary served for self-update; agent unit with `ExecStartPre=+ apply-update`; outgoing SMTP; 0.11.0: outgoing HTTPS to api.osv.dev from the master. |
| `sequence-diagram-as-built.drawio` | `sequence-diagram.drawio` | Replaces the systemd-timer flow with the real one: register + install link, config poll every 60 s, scan at the daily scan time (or on change / "Scan now"), one `POST /api/scan-result` per finding (401/400/413, and 429 for 0.11.0), then `POST /api/scan-complete` which removes stale findings. Modules are now built-in scans plus master-defined rule scans. |
| `sequence-diagram-self-update-as-built.drawio` | (new) | Signed self-update: offline Ed25519 signing, offer in the agent config, three signature/hash checks (agent twice, `apply-update` as root), exit code 75, restart, and the `POST /api/update-failed` alternative. |
| `sequence-diagram-inventory-osv-as-built.drawio` | (new) | 0.11.0: agent `POST /api/inventory` (202 / 204), master queries `api.osv.dev` (`/v1/querybatch`, `/v1/vulns/{id}`, 7-day cache), stores `vuln_scan` findings (`vuln_<package>`, `vuln_unfixed`, `vuln_none`, `vuln_lookup`); agents never contact osv.dev. |

`SQ4-communication-stream.drawio` (research phase) is not copied: its single
`POST /api/scan-result` exchange (key, timestamp, 401/400/200) is covered by
phase 4 of `sequence-diagram-as-built.drawio`.

## Exports

No draw.io CLI was available when these were made, so there are no SVG/PNG
exports. Open the files in draw.io (File > Export as) to make them, or run
`drawio --export --format svg <file>` where the desktop app is installed.
