# ADR-003: SQLite as the database

**Status:** Accepted (2026-09-15, research SQ3; design document 2026-10-17; still valid, see [architecture-as-built.md](../architecture-as-built.md) section 7)

## Context

The master stores every finding of every agent (history) plus the newest
result per check, users, settings and an audit log. Requirements:

- Install on one VPS by someone without IT staff: no database server to
  install, secure, tune or back up separately.
- Handle the expected load: tens of agents, each sending its findings once a
  day (the project plan targets companies with 10 to 100 employees).
- Safe by default: the database file is where all the findings of all
  customers are collected, so who can read it matters.
- Backups and restore must be simple.

## Options considered

| Option | Pros | Cons |
|--------|------|------|
| **SQLite (chosen)** | One file, embedded in the master binary, no extra service, no database user or network port. Many readers plus one writer; with WAL, readers do not block the writer. `sqlx` checks SQL at compile time | One writer at a time; one machine only; no built-in replication. If the master ever has to scale to hundreds of busy agents or to several master nodes, it has to be replaced |
| PostgreSQL | Many writers, mature, replication | A second service on the VPS with its own configuration, users, updates and backup routine, for a load that does not need it. Greenbone uses it (showroom SQ3.2) and needs several services |
| Elasticsearch / OpenSearch | Used by Wazuh for logs; powerful search | The Wazuh manager needs at least 4 GB RAM for this alone (research SQ3.2). Far beyond an SMB's means |
| Netdata-style in-memory database with disk persistence | Light, one binary | Not relational; hard to query for "newest result per check" and the history; we would write our own storage |

The research compared SQLite and PostgreSQL in detail (SQ3.1, SQ3.4) and only
described the others in the showroom.

## Criteria and how the options scored

| Criterion | SQLite | PostgreSQL | OpenSearch |
|-----------|--------|-----------|-----------|
| Extra service to install and run | none | yes | yes |
| Install effort for an admin without IT staff | none beyond the master | high (users, auth, backup) | very high |
| Concurrent writers | 1 (enough: tens of agents, once a day) | many | many |
| Backup | `VACUUM INTO` a file while running | pg_dump or similar | snapshots |
| Memory cost | inside the master (8.8 MB RSS in total at 0.1.0) | separate process | at least 4 GB (Wazuh minimum) |

Measured:

| What | Result | Source |
|------|--------|--------|
| PoC: 15 results from 2 simulated servers, written in parallel | all stored, no errors | research SQ3.3, [PoC code](../../SQ3/master-poc/) |
| Dashboard query on one year of data (10 agents, 5 checks, hourly: 438,000 rows, 58 MB file), first version with a window function | 1.1 to 1.6 s | [evidence](../phase-3-lunarscope-master/evidence/step-29-query-performance.txt) |
| Same, after adding the table `latest_results` (newest result per check) | 0.08 to 0.5 ms | same |
| Extra cost per stored finding for that table | 0.5 ms | same |

## Decision

SQLite through `sqlx`, in WAL mode with `synchronous = NORMAL`, a 5 s busy
timeout and foreign keys on (see [step 24](../phase-3-lunarscope-master/step-24-database-connection.md)).
The dashboard reads from a separate table `latest_results`, not from the full
history. The master deletes history older than 90 days (`--keep-days`) and
makes a daily backup with `VACUUM INTO`, keeping the newest 7
([change 0.4.0](../phase-3-lunarscope-master/change-0.4.0-history-cleanup-backups.md)).

## Consequences

Good:

- Nothing to install: the master is one binary and one file.
  The database sits in `/var/lib/lunarscope`, owner `lunarscope`, mode 600 in a
  750 folder ([step 33](../phase-3-lunarscope-master/step-33-end-to-end-test.md)).
- Fast enough: the slow dashboard query was fixed by changing the data model, not the database.
- Migrations are plain files run by `sqlx::migrate!` (currently 0001 to 0015).

Bad, and accepted:

- One writer. Fine for tens of agents; not measured for hundreds. The phase 4 performance test has a row for this ("master RSS per 100 agents", to measure; [test-plan-phase-4](../test-reports/test-plan-phase-4.md), results empty). We have not tested many agents writing at the same time beyond the 2-agent PoC.
- The master cannot run twice for availability. A master outage means no new data, but agents keep scanning and resend ([ADR-002](002-agent-pushes-to-master.md)).
- Secrets that must be readable are stored in it (the TOTP secret, see [ADR-009](009-dashboard-login-argon2-totp-csrf.md)); anyone who can read the file can read them. Hence the file mode.
- Moving to PostgreSQL later is possible (`sqlx` supports it, research SQ3.4) but would need work in the SQL that uses SQLite specifics (`json_each`, `VACUUM INTO`).

## Evidence

- Research Document internship (V2.0): SQ3, section 4.1 (databases), 4.2 (Wazuh, Greenbone, Netdata), 4.3 (PoC), 4.4 (ADR per component).
- Architecture Design Document (V1.0): section 7, ADR-002 "Master node stack".
- PoC code: [SQ3/master-poc](../../SQ3/master-poc/).
- As built: [step 23](../phase-3-lunarscope-master/step-23-database-setup.md), [step 24](../phase-3-lunarscope-master/step-24-database-connection.md), [step 29 query performance](../phase-3-lunarscope-master/evidence/step-29-query-performance.txt), [change 0.4.0 history cleanup and backups](../phase-3-lunarscope-master/change-0.4.0-history-cleanup-backups.md), data model in [architecture-as-built.md](../architecture-as-built.md) section 4.
