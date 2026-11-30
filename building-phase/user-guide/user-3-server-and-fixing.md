# User 3: a server and how to fix a finding

**Date:** 2026-11-30 | **Master:** 0.10.0

## The Servers page

**Servers** lists your connected servers as cards. Each card shows:

- the name and a status: **CRITICAL**, **WARNING**, **OK** or **WAITING** (the
  server has not reported yet),
- the **last check** and the check before that, and how many findings of each
  result there were,
- what is checked on this server (on or off per check),
- the time of the **daily check**.

Click **Show all checks of this server** (or the server name) for the server's
page.

## The server page

The page shows the **open findings** of one server first, worst first, then all
checks. If there is nothing open, it says "No open findings".

Click a finding to open its details:

| Field | Meaning |
|-------|---------|
| Title and problem | What is wrong, in plain words |
| Why it matters | What an attacker could do |
| **What should you do?** | The advice. Often a sentence to give to whoever manages the server |
| Technical details | The exact check, its name, and the command to fix it, with a **Copy** button |
| Last checked | When the agent looked |
| In this state since | How long it has been like this |

The checks Lunarscope does today:

| Topic | What it looks at |
|-------|------------------|
| Remote login (SSH) | May root log in directly? Are passwords accepted instead of keys only? |
| Firewall | Is the UFW firewall switched on? |
| Software updates | Are updates waiting, security updates first? |
| Known vulnerabilities (`vuln_scan`) | Which installed packages have known CVEs, and which version fixes them. Each vulnerable package is one finding with the CVE ids and the fixed version. "Lookup not possible" (Low) means the check could not be done |
| Services | Insecure or unneeded services installed, such as telnet, FTP, rsync, SNMP, NFS, LDAP (`services_scan`) |
| Accounts | Extra root accounts, duplicate IDs, empty passwords, password rules (`account_scan`) |
| File permissions | World-writable files, unexpected SUID files (`file_perms_scan`) |
| Lunarscope itself | Is Lunarscope's own agent (and, on the master server, the master) set up safely? |
| Your own rule sets | Extra checks your administrator added |

## Fix a finding

1. Open the finding and read **What should you do?**.
2. If you do not manage the server yourself, send that text to whoever does. The
   advice is written to be forwarded.
3. If you manage it, use the command under the technical details. Use **Copy**.
4. Check again (below). The finding changes to **Pass**, or disappears, and
   appears under **Fixed** on the dashboard.

Lunarscope only reads. It never changes your server. You make the fix.

Read-only users can see everything but cannot press the buttons that change
settings.

## Check now

The agent checks once a day. After a fix, you do not have to wait: press
**Check now** on the server's card. The server picks it up within about a
minute, checks, and sends the result. The card says "Check requested at ..."
and the page updates by itself. **Check all servers now** does this for all
servers.

Only administrators can press Check now. Read-only users ask an administrator.

## A finding stays after I fixed it

- Press Check now and wait two minutes.
- Check that the result is for the right server (the server name is on every
  line).
- "Low" with a text such as "Permission denied" means the agent was not allowed
  to look. That is not a failure of your server.
- Still the same? Ask your administrator to look at the agent log.

## Some findings you will see often

| Finding | Meaning |
|---------|---------|
| A package with a CVE (`vuln_<package>`) | The finding names the fixed version. Update the package (`sudo apt-get upgrade`); the NVD link explains each CVE |
| Pending security updates (High) | Installing updates fixes it: `sudo apt-get upgrade` |
| Firewall not active (High) | Enable UFW. Allow SSH first, or you lock yourself out |
| SSH accepts password logins (Medium) | Use keys, then turn password login off |
| SSH root login allowed (High) | Set `PermitRootLogin` to `no` or `prohibit-password` |
