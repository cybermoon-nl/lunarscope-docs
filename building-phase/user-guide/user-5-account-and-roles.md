# User 5: account, language, time format and roles

**Date:** 2026-11-30 | **Master:** 0.10.0

## Language

Lunarscope speaks **English** and **Dutch**. Without a choice, it uses the
language of your browser. Switch it with the language control in the top bar. It
is remembered in your browser. Rules and texts that your administrator wrote
show in the language you pick, if they have both.

## Dark mode

The **Dark mode** switch in the top bar switches between light and dark. The PDF report has
its own theme setting (Settings, General).

## Time zone and time format

Times on the dashboard use the **time zone** and **time format** of the whole
Lunarscope. Both are under **Settings, General**, which only administrators can
change:

| Setting | Options |
|---------|---------|
| Time zone | Any zone. The default is Europe/Amsterdam. Summer and winter time are handled |
| Time format | 24 hours (14:30) or 12 hours with AM/PM (2:30 PM) |

The time format also decides how times are shown in the e-mail report
settings. If the times look wrong, ask your administrator to check these.

## Your account

Open **Account**. Here you:

- set up or turn off **two-step login** and download the recovery key
  ([User 1](user-1-login-and-mfa.md)),
- set your own **e-mail report** ([User 4](user-4-reports.md)).

Your administrator sets or changes your password (Settings, Users). Ask them if
you forgot it.

## Roles

| Role | Can do |
|------|--------|
| **Admin** | Everything: see all pages, add and remove servers, Check now, change what is checked, own rule sets, users, settings, updates, activity log |
| **Read-only** | See the dashboard, servers, report and PDF. Use their own Account page (two-step login, own e-mail report). Cannot change anything else |

A read-only user who tries an admin page sees "Only admins can do this. Your
account is read-only." (403). This is on purpose: it is safe to give a
read-only account to someone who only needs to look, such as a manager or an
auditor.

## Activity log

Administrators can see **who changed what** under Settings, Activity log:
logins, failed logins, added servers, scan requests, settings, and so on, newest
first.

## Using Lunarscope on a phone

Tables turn into cards on screens up to 700 pixels wide: each row is a card with
labels, and buttons are large enough to tap.
