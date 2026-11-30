# User 1: log in, two-step login and the recovery key

**Date:** 2026-11-30 | **Master:** 0.10.0

## Log in

1. Open the address you got from your administrator, for example
   `https://lunarscope.example.nl`.
2. Type your **user name** and **password**. Press **Log in**.

You stay logged in for 12 hours. Press **Log out** (top right) when you are
done on a shared computer.

If you type a wrong password 5 times within a minute, you must wait a minute.
This only blocks your computer's address, not your colleagues.

If you do not have an account, ask your administrator. They add you under
Settings, Users.

## Two-step login (MFA)

Two-step login protects your account. After your password, Lunarscope also asks
for a **6-digit code from an app on your phone**. Someone who learns your
password still cannot log in without your phone. Set it up once. It takes
about two minutes.

### Set it up

1. Install an **authenticator app** on your phone, for example Google
   Authenticator, Microsoft Authenticator, or the one in your password manager.
2. In Lunarscope open **Account** (top right, your name).
3. In the panel **Two-step login**, add an account in the app and **scan the QR
   code**. If scanning does not work, type the key shown under "Can't scan?".
4. Type the 6-digit code the app shows, and press **Turn on two-step login**.

Your administrator can make two-step login required for everyone. Then you
see a notice after logging in and can only continue once it is on.

### Download the recovery key (important)

Right after you turn it on, the page offers **Download recovery key (PDF)**.
Do it now. You can download it without a code for **10 minutes** after turning
two-step login on. After that you need a current code from the app.

The PDF holds:

- your **recovery key** (a long text),
- a QR code for a **new phone** (it shows the same codes as before),
- three short steps for "Lost your phone?".

**Keep it safe.** Print it and put it somewhere safe, or save it in your
password manager. Do not keep it with your password, or on the phone that has
the authenticator app. Anyone with this sheet and your password can log in as
you.

### Log in with two-step login

1. Type your user name and password.
2. Type the 6-digit code from the app. Each code works **once**. If the app
   shows the same code you just used, wait for the next one.

Wrong code? Check that the time on your phone is right and use the newest
code. After 5 wrong codes you have to start again with your password.

### Lost your phone?

**With your recovery key:**

1. Log in with your user name and password as usual.
2. At the code step open **Lost your phone? Use your recovery key** and type
   the key. Spaces and capitals do not matter.
3. You are logged in and two-step login is **off**. Set it up again on your
   Account page. You get a new key, and the old sheet no longer works.

**With a new phone and the PDF:** scan the QR code on the sheet with the app on
the new phone. It shows the same codes as before. Nothing has to be reset.

**Without the key:** ask your administrator to turn off two-step login for you
(Settings, Users). If you are the only administrator, whoever manages the
master server can do it with the command `lunarscope-master reset-mfa <name>`
([admin guide 1](admin-1-install-master.md)).

### Turn it off

On the Account page, type the current code from the app and press **Turn off**.

## Tested

The two-step login was tested with an independent code generator, with QR-code
scans, and on a real phone
([test-2026-11-24](../phase-3-lunarscope-master/test-2026-11-24-agent-update-and-mfa.md)).
