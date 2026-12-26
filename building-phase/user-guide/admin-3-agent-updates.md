# Administrator 3: signed agent updates

**Date:** 2026-11-30 | **Master:** 0.10.0 | **Agent:** 0.5.2

You can update all agents from the dashboard. Nobody has to log in on the
servers. The update is **signed on your own computer** with a key that the
master never has. So even a hacked master cannot make your servers run other
code, and cannot make them go back to an older version.

Sources: [change-0.4.0-agent-self-update.md](../phase-3-lunarscope-master/change-0.4.0-agent-self-update.md),
[fix-0.10.0-stuck-agent-updates.md](../phase-3-lunarscope-master/fix-0.10.0-stuck-agent-updates.md),
and the usage text of `lunarscope-agent`.

## The agent commands

```text
lunarscope-agent --version
lunarscope-agent update-keygen <dir>
lunarscope-agent update-sign --key <private key> [--version <x.y.z>] <binary>
lunarscope-agent apply-update [--state-dir <dir>] [--target <path>]
```

`apply-update` is run by the systemd unit as root before every start. You do
not run it yourself.

## One time: make the key pair

On your own computer, not on the master:

```bash
./target/release/lunarscope-agent update-keygen ~/.config/lunarscope
```

This writes two files in that folder:

- `update-signing.key`: the **private key** (mode 600). Keep it safe and never
  copy it to the master. It is in `.gitignore`.
- `update-key.pub`: the public key.

Copy `update-key.pub` over the file of the same name in the agent repository
and **build the agent again**. The public key is built into the agent. An agent
built while `update-key.pub` holds no key never updates itself, and it now
reports that to the master.

Agents installed before the key was built in need **one reinstall** (a new
connect command). If the private key is lost or stolen, make a new pair and
reinstall every agent once.

## For every release

1. Raise `version` in the agent's `Cargo.toml`.
2. Build and sign:

   ```bash
   cargo build --release
   ./target/release/lunarscope-agent update-sign \
       --key ~/.config/lunarscope/update-signing.key \
       target/release/lunarscope-agent
   ```

   This writes `target/release/lunarscope-agent.sig`. Since agent 0.6.1,
   `update-sign` asks the binary for its own version and signs that, and it
   refuses a `--version` that doesn't match. You only need `--version` for a
   file that can't report its version. **Still check the version in the
   output:** if you forgot to raise it in `Cargo.toml`, the binary is the old
   version and agents won't install it. (In the 0.10.0 fix the old 0.5.1 was
   signed again by mistake, because the demo had not been synchronised.)
3. Put both files where `--agent-binary` points: the binary and
   `<binary>.sig` next to it. Restart the master.
4. The master log says `signed update 0.5.2`. If the binary and the `.sig` do
   not match, the master refuses to start (".sig was made for another
   binary").

## Update from the dashboard

Open **Settings, Lunarscope updates**. The page shows the signed release on
offer and, per server, the version and a status.

- **Update** (one server) or **Update all (n)** (every server with an older
  version). Both ask for a confirmation and write a line in the activity log.
- Within about a minute the agent downloads the update, checks it, restarts
  itself and shows the new version. Nothing is reinstalled.
- Without a `.sig` the page says how to sign and shows no buttons.

### Statuses

| Status | Meaning | What to do |
|--------|---------|------------|
| Up to date | Runs the offered version or newer | Nothing |
| Older version | Runs an older version | Press Update |
| Update requested, at the next contact | You pressed Update, the agent has not picked it up yet | Wait a minute or two |
| **Update failed: ...** | The agent tried and reports why, with the time (for example "the signature doesn't match the built-in update key") | Read the reason, fix it, press **Try again** |
| **Stuck** | The agent got the offer at least 3 minutes ago and still reports the old version. Older agents (0.5.1 and below) cannot report a reason | Look at the agent log on the server: `journalctl -u lunarscope-agent`. Press **Try again** |
| Version "unknown (older than 0.4.0)" | Too old to update itself | Reinstall once with a new connect command |

**Try again** starts over. It clears the offer time and the error, and gives
every agent a new configuration, so even old agents (0.5.0, 0.5.1) try the
offer again. An agent that failed also retries by itself after 10 minutes.

## What the agent checks (why this is safe)

1. Before downloading: the offer is a **newer** version and a public key is
   built in.
2. After downloading: the Ed25519 signature, the SHA-256 of the file and a size
   limit of 64 MiB.
3. A second check as root, right before the file is installed
   (`ExecStartPre=+... apply-update`). If the check fails, the old agent keeps
   running.

## Common problems

| Symptom | Cause |
|---------|-------|
| Page says no signed update | No `<binary>.sig` next to `--agent-binary`, or the master was not restarted |
| Stays on the old version after Update | Wrong version signed. Compare `lunarscope-agent --version` on the server with the version in the master start log |
| "update ... not installed: the signature doesn't match the built-in update key" | Signed with another key than the one built in the agent |
| "this agent has no update key built in" | The agent was built with an empty `update-key.pub`. Install the new version by hand (a new connect command) |
| Update works on one server only | Other servers are older than 0.4.0, or their key is missing. Check the status column |

After an update, the status "Older version" disappears at the next contact
and the request is cleared.
