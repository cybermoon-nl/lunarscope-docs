# User 2: read the dashboard

**Date:** 2026-11-30 | **Master:** 0.10.0

The **Dashboard** is the first page after you log in. It answers one question:
how safe are my servers, based on the latest checks?

The page refreshes itself every 30 seconds. You do not have to reload it.

## What the colours mean

Every check ends in one of five results. Open "What do the colours mean?" on the
page to see them again.

| Result | Meaning | What to do |
|--------|---------|------------|
| **Critical** | Serious danger | Fix today |
| **High** | Real risk | Fix this week |
| **Medium** | Makes an attack easier | Plan a fix |
| **Low** | Small risk, or something that could not be checked | Look at it when you have time |
| **Pass** ("In orde") | Fine | Nothing |

The same colours are used everywhere: dashboard, server page, report and e-mail.
Colours are never the only sign: every badge also has its word.

## The tiles at the top

The row of tiles counts the checks per result: **Servers**, Critical, High,
Medium, Low and Pass.

- Click a result tile to show only those results. Click it again to remove the
  filter. You can switch on several tiles at once, for example Critical and
  High.
- Click the **Servers** tile to choose which servers you want to see. Nothing
  chosen means all servers.

The counts follow the filters, so you can see "how many High on `web-01`".

## Changed since the previous check

This panel shows what changed between the last check and the one before it:

- **New problems**: things that were fine (or not there) and now are not.
- **Fixed**: problems that are gone.

Click an item to jump to it in the list below. The panel follows the server
filter. If there is nothing, it says "None".

This is the quickest way to see "did my fix work?" and "did something new
appear?".

Vulnerability findings (one per package, with CVE ids) are in the same list and
have the same colours.

## All checks (the list)

Under the panel, the list shows every check of every server: the server, the
topic (for example Firewall), what was checked, the result and when it was last
checked.

Use the filters above the list:

| Filter | What it does |
|--------|--------------|
| Severity | Same as the tiles |
| Server | Only one or more servers |
| Topic | Only one kind of check, for example Software updates |
| Search | A word, for example `firewall` or a server name |
| Only show problems | Hides the Pass lines |
| Clear filters | Back to everything |

Click a line to open its details: see [User 3](user-3-server-and-fixing.md).

## Is a server missing, or old?

A server that has not been in contact for more than **25 hours** is marked
"No contact with this server for more than 25 hours: is it switched on?". The
agent checks once a day, so a day without contact usually means the server is
off or cannot reach the master. A new server shows as WAITING until its first
check (a few minutes after connecting).

## No servers yet

A new Lunarscope shows three steps to get started. The first is "Add server"
(your administrator does this, see [admin guide 2](admin-2-add-server.md)).

## The security score

The dashboard counts checks. The **score per server** (0 to 100) is on the
Report page: see [User 4](user-4-reports.md).
