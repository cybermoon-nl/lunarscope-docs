# Change 0.13.0: one-command onboarding and a separate master per client

Versions: master 0.13.0 (agent 0.6.1 unchanged). Date: 2026-12-20.

The first test client, Softlapp, gets its own master on
`https://softlapp.lunarscope.nl`. The person installing the agent on their
servers should only have to run:

```bash
curl -fsSL https://softlapp.lunarscope.nl/onboard | sudo bash
```

There is no step in the dashboard per server. The script works out the
hostname, public IP and other details by itself.

## 1. Onboarding: `GET /onboard` and `POST /onboard`

**Before:** an admin first added each server under Servers → Add server.
That made a one-time link (`/install/<token>`, valid for 1 hour) holding
that server's key.

**Now:** there is also an open command that works for every new server.

1. `GET /onboard` returns a script with **no secret** in it.
2. The script checks that it runs as root and that the server is x86-64.
   It also checks for **glibc 2.39 or newer** (Ubuntu 24.04+, Debian 13+),
   because the agent binary is built against that. An older system is
   refused **before** it registers, so it leaves nothing on the master.
   Tested on Debian 12: "needs glibc 2.39 or newer … has 2.36", and 0
   pending rows.
3. It collects:
   - the hostname (`hostname -f`, or `uname -n`);
   - the OS (`PRETTY_NAME` from `/etc/os-release`);
   - the kernel and architecture (`uname -r`, `uname -m`);
   - the local addresses (`ip -o addr show scope global`);
   - `/etc/machine-id`.
4. It posts these to `POST /onboard` (form-encoded, with
   `curl --data-urlencode`, so no quoting problems).
5. The **public IP** is not fetched from a third-party service. The master
   records the address it sees: behind Caddy, the last `X-Forwarded-For`
   entry, the same rule as the login limit.
6. The master answers with `agent_id`, `api_key`, the binary's `sha256`
   and `public_ip`. The script checks the format of each (UUID,
   `lsk_` + 64 hex, 64 hex) before it uses them.
7. It then installs the agent the same way an install link does:
   - the download is checked against the SHA-256;
   - the config file gets mode 640, `root:lunarscope`;
   - the systemd unit is installed.

   That part is now one shared function, `install::install_steps()`.
8. **A second run is refused** when `/etc/lunarscope/config.toml` exists.
   This prevents duplicate servers. `LUNARSCOPE_REINSTALL=1` registers the
   server again as a new one.

Two improvements also apply to the install link, because the install
steps are shared:

- **The binary is test-run first.** It is started once with `--version`
  before it is installed. If that fails, the message says it needs glibc
  2.39.
- **The download goes to `/usr/local/bin/.lunarscope-agent.XXXXXX`**, not
  to `/tmp`, because `/tmp` may be mounted `noexec`.

## 2. Why approval: anyone can run the command

`/onboard` needs no key, so anyone who can reach the master can register
a server. With Gijs, three options were weighed:

- an enrollment key in the command;
- a time window for onboarding;
- **open, with approval**.

The last one was chosen: the command stays as simple as possible, and an
admin decides.

- **New servers go to a separate table, `pending_agents`** (migration
  `0016_onboarding.sql`). They are not in `agents`, so the server list,
  dashboard, report, updates and "Scan all" don't see them. None of those
  queries had to change.
- **The key works, but gets 403** on every agent call
  (`auth::authenticate`), with the message "this server waits for
  approval…". Nothing a pending server sends is stored.
  - The 403 does **not** count as a wrong key in the per-address failure
    limit, so polling every minute doesn't lock out the address.
  - Agent 0.6.1 already retries every 60 s on any error, and its log says
    `master answered 403 Forbidden for the configuration`. No agent change
    was needed.
- **Approve** (`POST /agents/pending/{id}/approve`, admin only) moves the
  row into `agents` in one transaction. The id, key hash and public IP
  (as `last_address`) stay the same. The existing trigger switches on the
  built-in scans. The agent's next poll (within 1 minute) gets its
  configuration and it scans at once.
- **Reject** (`POST /agents/pending/{id}/reject`) deletes the row, and the
  key gets 401 from then on.
- **Limits:**
  - at most `ONBOARD_PER_HOUR = 5` registrations per address per hour (a
    new `onboard` bucket in `rate_limit`);
  - at most `MAX_PENDING = 25` servers waiting at once. This is one
    statement (`INSERT … SELECT … WHERE COUNT(*) < ?`), so two requests at
    the same time can't both get past the count.
- **Input checks:**
  - hostname: `[A-Za-z0-9._-]`, at most 253 characters;
  - OS: no control characters, at most 200;
  - kernel and architecture: name characters only;
  - local addresses: hex, `.:,/%-`, at most 500;
  - machine id: hex, at most 64.

  Everything else gets 400. Tera escapes the texts on the page.
- **Activity log:** "server registered" (by `onboarding`, with the
  address), "server approved" and "server rejected" (by the admin).

**Dashboard:**

- **Servers page:**
  - the onboard command with a Copy button (admins only);
  - a "Waiting for approval" table with the hostname, public and local
    addresses, OS, kernel, architecture, machine id and sign-up time;
  - a "Name already in use" badge when an approved server has the same
    hostname, which may mean it was reinstalled.
- **Read-only users** see the list but get no buttons; POSTs give 403.
- **Home page:** "New servers waiting for approval: N", with a link.
- All texts are in English and Dutch.

## 3. A separate master per client on the shared server

`install/setup-client.sh <client> <domain> <port> [cpu% memory-MB disk-GB]`
(new in the master repo) sets up one client next to the demo, on the
same server. Running it again updates the binaries and limits, and keeps
the data and the password.

| What | Softlapp |
|------|----------|
| Linux user (no login) | `client-softlapp` |
| Limits (systemd slice `client-softlapp.slice`) | `MemoryMax=200M` (`MemoryHigh=180M`, no swap), `CPUQuota=25%`, `IOWeight=50`, `TasksMax=128` |
| Disk limit | 2 GB ext4 image `/srv/client-softlapp.img`, loop-mounted on `/var/lib/client-softlapp` (`nodev,nosuid,noexec`, in `/etc/fstab`); database and 7 daily backups live there |
| Service | `lunarscope-softlapp.service` on `127.0.0.1:3050`, same hardening as the demo, `RequiresMountsFor`, history kept 90 days |
| HTTPS | Caddy site `softlapp.lunarscope.nl` (TLS 1.3, Let's Encrypt), log `/var/log/caddy/client-softlapp.log`; the old Caddyfile is kept as `Caddyfile.before-client-softlapp` |
| Dashboard login | user `client-softlapp` (admin), random password in `/root/client-softlapp-dashboard-password` (mode 600, root only) |
| E-mail | not yet: no `/etc/client-softlapp/smtp.toml` |
| Agent updates | off (no signed `.sig` next to the binary yet) |

**Why a slice:** the limits apply to everything of this client, not to one
process, and `systemctl show client-softlapp.slice` shows them. The disk
limit is an image file because ext4 on `/` has no quotas switched on, and
a slice can't limit disk space.

**Measured after the start:**

- the service uses 10 MB (the demo master uses about 145 MB);
- `MemoryMax=209715200` and `CPUQuotaPerSecUSec=250ms` are set on the
  slice;
- `df` shows 2.0 GB with 1.9 GB free;
- the demo (`lunarscope.nl`) still answers 200.

## Tests

**Unit and route tests:** `src/routes/onboard.rs`, 9 new. The master now
has 418 tests and the modules 131, all passing. Clippy (`-D warnings`)
and `cargo fmt --check` are clean.

| Test | Checks |
|------|--------|
| `script_is_valid_bash_without_placeholders` | `bash -n`; no `@…@` left; glibc check → register → answer check → install, in that order; no key in the script |
| `get_onboard_serves_the_script_without_login` | 200 without a session, `text/x-shellscript` |
| `without_agent_binary_onboarding_is_refused` | GET and POST 503, nothing stored |
| `onboarded_server_waits_until_approved` | 201 with id/key/sha256/public IP; only the hash stored; 25 polls all get 403 (no lockout); Servers page shows host, IP, OS and local addresses and the command; dashboard notice; approve → agent with `last_address` and scans, config 200, notice gone, 2 activity-log lines |
| `rejected_server_loses_its_key` | reject → 401; approving afterwards does nothing |
| `viewer_cannot_approve_or_reject` | 403 for both; the list without buttons and without the command |
| `bad_fields_are_refused` | `;`, empty, newline, space, non-hex machine id, `<script>`, missing fields → 400; empty optional fields are fine |
| `one_address_may_register_five_times_an_hour` | the 6th from the same address gets 429; another address gets 201 |
| `at_most_max_pending_servers_wait` | the 26th gets 503 "already waiting" |

**Mutation checks** (6, all caught):

- the limit `<` changed to `<=`;
- a pending key gets 401 instead of 403;
- the hostname check removed;
- the rate limit `take` changed to `check`;
- approving keeps the pending row;
- the OS check removed.

**End to end, local** (Ubuntu 24.04 container, master 0.13.0 on
127.0.0.1):

1. `curl … /onboard | bash` registered `softlapp-web-01` with "Ubuntu
   24.04.5 LTS".
2. A second run was refused, with the reinstall hint.
3. The agent log showed `403 Forbidden`.
4. After logging in, the Servers page showed "Wacht op goedkeuring (1)".
5. Approve gave 303. The agent's next poll got version 1 with 7 scans, and
   it sent 25 findings (25 accepted) and 84 packages.
6. The activity log had "server registered / logged in / server
   approved".

**End to end, live** (`https://softlapp.lunarscope.nl`, from a container
on the laptop):

- Registration worked over TLS 1.3 with the Let's Encrypt certificate.
- The master recorded the real public IP through Caddy.
- `config.toml` was mode 640, `root:lunarscope`.
- The agent got `403 Forbidden` while pending.
- The test registration was then deleted, so Softlapp's master starts
  empty (0 pending, 0 servers). Its "server registered" line stays in the
  activity log.

## Still open

- **Approving a server for real** on the live instance is left to the
  user. It was tested locally, and with route tests.
- **E-mail** for Softlapp: fill in `/etc/client-softlapp/smtp.toml`.
- **Signed agent updates** for Softlapp: put `lunarscope-agent.sig` next to
  the binary and run `setup-client.sh` again.
- **Older servers:** the agent needs glibc 2.39, so it doesn't run on
  Ubuntu 22.04 or Debian 12. The script says so clearly. A
  musl/static build would remove this limit.
