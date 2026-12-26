# User 4: reports

**Date:** 2026-11-30 | **Master:** 0.10.0

## The Report page

Open **Report** in the top menu. It is made for managers: no technical words,
one page.

- **Verdict:** a box with the overall state. It follows the **weakest server**
  that has results.
- **Security score:** a number out of 100 per server (100 is best), shown as a
  circle. Click a circle to see that server's problems.
- **Fix these first:** the Critical and High findings, with what to do. If there
  are none, it says "No Critical or High findings."
- **Per-server breakdown:** a table with each server and its score.

### How the score is calculated

Each server starts at **100** and loses points per problem:

| Problem | Points lost |
|---------|-------------|
| Critical | 20 |
| High | 8 |
| Medium | 3 |
| Low | 1 |

Each server has its own score, and the weakest one decides the verdict. The page
explains this too, under the score. The overall number is the average of the
servers that have results.

## The PDF

Press the PDF button on the Report page to download **the same report as a
PDF** (A4). Use it for a meeting or for your records. It also shows the address
of each server next to its name. The PDF uses the theme set under Settings,
General (light or the same as on screen).

## The report by e-mail (Account page)

Every user can get their own report by e-mail, with the PDF attached. Open
**Account**, panel **Report by e-mail**.

1. Switch the report **on**.
2. Choose **when**: a weekday, or "On the 1st of every month".
3. Choose the **time**. The list follows the time format of your Settings
   (24 hours or AM/PM).
4. Type the **recipients** (e-mail addresses).
5. Choose the **language** of the e-mail.
6. Press **Save**. Press **Send the report now** to test.

The e-mail has a verdict box, counts per result, a score per server and "Fix
these first" cards with advice. Programs that do not show formatted mail show a
text version.

Notes:

- Each user has **their own** report. Changing yours does not change anyone
  else's.
- The mail server is set up by your administrator in a file on the server. You
  only see the sender address. If the panel says there is no mail server, ask
  your administrator ([admin guide 1](admin-1-install-master.md)).
- If sending fails, the panel shows the error and its time. Lunarscope tries
  again later.
- Administrators see an overview of everybody's report under Settings, E-mail.
  Read-only users can also set up their own report.
