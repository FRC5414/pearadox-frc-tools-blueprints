# Forgot password

**Who uses it:** students, parents (anyone who signs in with a password)
**Part of:** Portal
**Builds on:** [accounts-sign-in.md](accounts-sign-in.md)

## Why it exists

Anyone using a password will forget it eventually, and most sign-in trouble
happens outside of any hours when a mentor is around to help in person, so
the fix has to work entirely on its own.

## What it does

- Someone who can't sign in requests a reset by entering either their email
  or, for students, their identifying number.
- If that identifies a real, currently active account with an email on
  file, a one-time reset link is emailed to it.
- The confirmation message shown afterward is the same either way, whether
  or not something actually matched, so the tool can't be used to check
  whether a given email or number is registered.
- Clicking the emailed link lets the person set a brand-new password, once,
  before the link expires or gets used.
- A brand-new parent account, which has no password at all yet, uses this
  exact same emailed-link mechanism for setting its very first password, as
  a welcome link rather than a reset.

## How it flows

1. The person opens "forgot password" and enters their email or student
   number.
2. They submit and see a generic confirmation message no matter what
   happened behind the scenes.
3. They check their email and click the link.
4. They set a new password.
5. They sign in normally with it.

## Rules and edge cases

- The confirmation message never reveals whether the identifier actually
  matched an account. Showing a different message for "found" versus "not
  found" would let someone probe which emails or numbers are registered.
- A turned-off login (see disabling an account) behaves exactly like a
  non-existent one here: no email goes out, and nothing distinguishes it
  from an account that was never registered at all.
- Each reset link works exactly once and stops working after it's used or
  after a bounded amount of time, whichever comes first. Requesting a new
  link invalidates any older, unused one.
- If an account genuinely has no email on file, the person is told plainly
  to ask a mentor for help instead of being sent nowhere.
- Outgoing email for this flow shares the same overall sending capacity as
  every other email the system sends. A very large burst of reset requests
  all at once, for example right after a mass account import, can use up
  that day's capacity; the interface says so plainly and asks the person to
  try again the next day, rather than failing silently.

## What it needs to remember

A short-lived, one-time reset token tied to exactly one account, when it
expires, and whether it has already been used.

## What the screen looks like

```
+--------------------------------------------------+
| Forgot your password?                              |
+--------------------------------------------------+
| Email or student ID     [______________]           |
|                                                    |
|              [ Send reset link ]                    |
+--------------------------------------------------+
| "If that account exists, a reset link is on its    |
|  way. Check your email."                            |
+--------------------------------------------------+

+--------------------------------------------------+
| Set a new password                                  |
+--------------------------------------------------+
| New password         [______________]              |
| Confirm password      [______________]              |
|              [ Set new password ]                   |
+--------------------------------------------------+
```

## How to check it works

- [ ] Request a reset for a real, active account's email: a confirmation
      message appears, and an email with a working link arrives.
- [ ] Set a new password from that link and sign in with it.
- [ ] **Should NOT work:** requesting a reset for an email that isn't
      registered should show the exact same confirmation message, with no
      email sent and no hint that nothing happened.
- [ ] **Should NOT work:** clicking a reset link a second time, after
      already using it once, should be refused.

## Related

- [accounts-sign-in.md](accounts-sign-in.md)
- [accounts-disable-account.md](accounts-disable-account.md)
