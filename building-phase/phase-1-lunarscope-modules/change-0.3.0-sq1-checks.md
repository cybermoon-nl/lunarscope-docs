# Change (0.3.0) — SQ1 checks: `services_scan`, `account_scan`, `file_perms_scan`

**Repos:** `lunarscope-modules` 0.3.0 (now in `lunarscope-master/modules/`),
`lunarscope-master` (migration 0014 and EN/NL texts), `lunarscope-agent`
(no source change)
**Date:** 2026-11-30
**Status:** Done — code, tests and mutation checks; run for real on the dev
laptop (Fedora); not committed; not tried on a real Ubuntu 24.04 server

## Why

Research question SQ1 concluded that a small-business server needs checks on
five areas: package vulnerabilities, SSH hardening, unnecessary or insecure
services, the firewall and account integrity. SSH (`ssh_scan`), firewall
(`firewall_scan`) and packages (`package_scan`) existed. Three areas were
missing, with these references:

| Area | Reference |
|------|-----------|
| Unnecessary/insecure services | CIS Ubuntu 24.04 2.1.x, NIST SP 800-123 |
| Account integrity | CIS 5.4.2.1 and 7.2.2, Lynis AUTH-9262, AUTH-9282, AUTH-9286 |
| File permissions | CIS 7.1.11 and 7.1.13 |

## What was built

All three modules follow the existing style: pure parse/evaluate functions
tested with fixed input, thin functions that read files or run commands
(`LC_ALL=C`), a `Pass` finding for every check that is fine, no panics, and
they work as the unprivileged user `lunarscope`. What cannot be seen without
root is a Low finding, never an error.

### `services_scan`

`dpkg-query -W -f='${Package} ${db:Status-Abbrev}\n'` for installed
packages, `systemctl is-enabled` / `is-active` for the state (shown in the
description). Without `dpkg-query` (not Debian/Ubuntu) one **Pass**
"not applicable" is given, not an alarm; another start error is Low.

### `account_scan`

Works on a root path (tests use a temporary tree). `/etc/shadow` is not
readable for the agent: one **Low** finding `account_shadow_readable` says
the empty-password check needs root, with a command for an administrator
(`sudo awk -F: '($2 == "") {print $1}' /etc/shadow`). The mode of the file
is checked with metadata, which works without root.

### `file_perms_scan`

`std::fs` only, no new dependencies. Walks `/etc /usr /bin /sbin /lib /boot
/var/lib` breadth first (so `/usr/bin` comes before `/usr/share` when the
cap is hit), skips `/proc /sys /dev /run /tmp /var/tmp`, symlinks (also
symlinked roots such as `/bin`) and other filesystems (device number), stops
after 200 000 entries and lists at most 10 paths. A Pass says what was not
checked (cap reached, folders that need root).

## Checks

| Check | Module | Result when bad | Tests |
|-------|--------|-----------------|-------|
| `services_telnet_server` | services | Critical: telnetd, inetutils-telnetd, telnetd-ssl installed | `each_item_has_its_severity` |
| `services_ftp_server` | services | High: vsftpd, proftpd-basic, pure-ftpd | same |
| `services_rsync_daemon` | services | Medium: rsync service enabled or running (client alone is fine); Low without systemctl | `rsync_package_alone_is_fine_but_the_daemon_is_not`, `rsync_without_systemctl_is_low` |
| `services_snmp` | services | Medium: snmpd | `each_item_has_its_severity` |
| `services_nfs_server` | services | Medium: nfs-kernel-server | same |
| `services_ldap_server` | services | Medium: slapd | same |
| `services_plaintext_clients` | services | Low: telnet, ftp, inetutils-telnet, inetutils-ftp | same |
| `services_checkable` | services | Pass (no dpkg: not applicable) or Low (dpkg failed) | 2 tests |
| `account_uid0` | account | Critical: other account than root with UID 0 | 2 tests |
| `account_duplicate_uids` | account | High: two accounts, one UID | 1 test |
| `account_empty_passwords` | account | Critical: empty field in `/etc/shadow` | 2 tests |
| `account_shadow_readable` | account | Low: shadow not readable (needs root) | 2 tests |
| `account_shadow_permissions` | account | High: others have any access (mask `0o007`) | 1 test |
| `account_password_expiry` | account | Low: `PASS_MAX_DAYS` missing, > 365, negative or not a number (last line wins) | 3 tests |
| `account_password_quality` | account | Low: no `libpam-pwquality` and no `pam_pwquality` in `common-password`; Pass "not applicable" without dpkg and without that file | 1 test |
| `file_perms_world_writable` | file_perms | High: world-writable file, or directory without sticky bit | 3 tests |
| `file_perms_unexpected_suid` | file_perms | Medium: SUID/SGID file whose name is not on `SUID_BASELINE` | 4 tests |

Counts: `services_scan` 15, `account_scan` 20, `file_perms_scan` 15 unit
tests (50 new), plus 1 new public API test. Modules: **113** unit + **8**
public API tests.

### Master

- Migration `0014_sq1_scans.sql` (modelled on 0010): three built-in scans,
  switched on for existing agents, `config_version + 1`.
- EN and NL texts (`scanname_`, and `check_`, `problem_`, `why_`, `fix_` for
  all 17 checks) next to the `lunarscope_scan` block; the i18n test lists all
  new checks.
- Tests with the list of built-in scans updated (`db`, `routes/api`); two
  tests that hard-coded the number of scans (`routes/agents`, `routes/login`)
  now compare with the number a new agent starts with. New test
  `migration_14_...` (runs to version 14 only). Master **403** tests pass,
  with the other session's migration 0015 (`vuln_scan`) included.

### Agent

`modules_for` uses `all_modules()`, so nothing changed in the source. Built
against the local modules with `cargo --config patch...` in a scratch copy:
78 tests pass, clippy clean. The real `Cargo.toml` still points at tag
`v0.2.0`; it needs `v0.3.0` after the modules release.

## Mutation checks

Each deliberate bug applied, `cargo test` run, file restored.

| # | Mutation | Caught by |
|---|----------|-----------|
| S1 | telnet server severity Critical to High | `each_item_has_its_severity` |
| S2 | "installed" read from the first status letter | `parses_dpkg_query_output` |
| S3 | rsync only counted when enabled, not when running | `rsync_package_alone_is_fine_but_the_daemon_is_not` |
| S4 | missing `dpkg-query` no longer "not applicable" | `dpkg_query_results_are_sorted_out` (**needed an extra test**: the logic was inside the command call) |
| S5 | package filter inverted | 4 tests |
| A1 | shadow mask `0o007` to `0o077` | `a_good_system_passes_everything`, `shadow_readable_by_others_is_high` |
| A2 | UID 0 check includes root | 3 tests |
| A3 | first `PASS_MAX_DAYS` wins | `pass_max_days_is_parsed` |
| A4 | installed `libpam-pwquality` ignored | `password_quality_rules` |
| A5 | expiry limit 365 to 366 | `password_expiry_limits` |
| A6 | shadow-unreadable branch on wrong error kind | `unreadable_shadow_is_one_low_finding_with_a_manual_command` |
| F1 | sticky bit ignored | `sticky_bit_makes_a_world_writable_dir_fine` |
| F2 | baseline comparison dropped | `baseline_programs_are_not_reported` |
| F3 | other filesystems entered | `other_filesystems_are_not_entered` |
| F4 | symlinks followed | `symlinks_are_not_followed_or_judged` |
| F5 | cap off by one | `the_walk_stops_at_the_cap_and_says_so` |
| F6 | SGID ignored | `suid_and_sgid_outside_the_baseline_are_found` |
| M1 | migration 0014 skips `account_scan` for existing agents | `migration_14_...`, `migration_3_...` |
| M2 | migration 0014 no `config_version` bump | `migration_14_...` |
| M3 | `why_account_uid0` text missing | i18n test |
| M4 | scan name of `file_perms_scan` missing | i18n test |

All 21 caught. One mutation (removing the `is_symlink()` skip) is
equivalent: `DirEntry::metadata` does not follow symlinks, so a link is
neither file nor directory; F4 tests the real risk instead. A note for
mutation scripts: restoring a file with an older modification time makes
cargo reuse the mutated build; touch the file after restoring.

## Real run (dev laptop, Fedora, user `gijs`)

```
== services_scan ==
[Pass] services_checkable: Not applicable: dpkg-query was not found, so this is not a Debian/Ubuntu system and the installed-package checks were skipped
[Pass] services_rsync_daemon: The rsync daemon is not enabled or running
(37.091221ms)
== account_scan ==
[Pass] account_uid0: Only root has user ID 0
[Pass] account_duplicate_uids: Every account has its own user ID
[Low] account_shadow_readable: Could not check for accounts without a password: /etc/shadow cannot be read (this needs root and the agent runs as an unprivileged user)
        fix: Check by hand as an administrator: sudo awk -F: '($2 == "") {print $1}' /etc/shadow (no output is good)
[Pass] account_shadow_permissions: /etc/shadow is not accessible for other users (mode 0)
[Low] account_password_expiry: Passwords may stay the same for 99999 days (PASS_MAX_DAYS in /etc/login.defs); more than 365 days is too long
        fix: Set 'PASS_MAX_DAYS 365' (or lower) in /etc/login.defs; for existing accounts use 'sudo chage -M 365 <name>'
[Pass] account_password_quality: Not applicable: this is not a Debian/Ubuntu system (no dpkg-query, no /etc/pam.d/common-password)
(1.157966ms)
== file_perms_scan ==
[Pass] file_perms_world_writable: No world-writable files or folders without sticky bit in the system folders (not everything was checked: the walk stopped after 200000 files and folders, 73 folders could not be entered without root)
[Medium] file_perms_unexpected_suid: 8 SUID/SGID program(s) that are not on the list of normal Ubuntu programs; they run with the rights of their owner: /usr/bin/grub2-set-bootflag, /usr/bin/lockdev, /usr/bin/nvidia-modprobe, /usr/bin/pam_timestamp_check, /usr/bin/userhelper, /usr/lib/claude-desktop/chrome-sandbox, /usr/libexec/qemu-bridge-helper, /usr/libexec/spice-gtk-x86_64/spice-client-glib-usb-acl-helper
        fix: Check each program: dpkg -S <path> shows which package it belongs to. If it is not needed: sudo chmod u-s,g-s <path>
(249.37374ms)
```

(The first `file_perms_scan` run, depth first, reached the 200 000 cap before
`/usr/bin` and found nothing; it became breadth first because of that. The
8 programs above are Fedora's, not Ubuntu's.) Without `dpkg-query` the
package checks say "not applicable" and no false alarm appears; `/etc/shadow`
gives the Low finding as designed; `PASS_MAX_DAYS 99999` is a true Low.

## Limits and open points

- **`SUID_BASELINE` was written from knowledge of Ubuntu 24.04 packages, not
  checked on a clean install.** Compare it with
  `find / -xdev -perm /6000 -type f` on a fresh server and extend it. It
  compares file names only, so a malicious program named `su` is not seen.
- Needs root, so not checked by the agent: accounts with an empty password
  (reported as Low with a manual command), folders such as `/var/lib/private`
  (counted in the description). Giving the agent the `shadow` group would
  allow the first check, but also lets it read all password hashes; not done.
- The walk stops at 200 000 entries (reached on this laptop; a normal Ubuntu
  server has far fewer). A world-writable file in a folder the agent cannot
  enter is not seen.
- `services_scan` flags a package that is installed even when its service is
  off (the state is only shown); socket-activated or inetd services are not
  followed. Server package names are the Ubuntu ones.
- Not tried on a real Ubuntu 24.04 server; no release or tag made. Agent
  `Cargo.toml` still points at modules `v0.2.0`.
