# The accounts admin page, with sign-in activity

**Who uses it:** admins
**Part of:** Portal
**Builds on:** [accounts-disable-account.md](accounts-disable-account.md), [accounts-sign-in.md](accounts-sign-in.md)

## Why it exists

With several ways for one person to end up with two logins (see disabling
an account), an admin needed one place to find every login in the system,
spot likely duplicates, and get enough evidence to decide which one is
actually being used before turning the other off. Knowing that two accounts
share a name isn't enough on its own; knowing WHICH one someone actually
signs into is the missing piece.

## What it does

- One admin page lists every account in the system, across every role.
- A search box finds accounts by name.
- Tabs narrow the list down: everyone, only accounts that share a name with
  another account (a hint at duplicates), only currently active logins, or
  only turned-off logins.
- Each row shows the person's name, their role, and their most recent
  sign-in, along with how many times they've signed in recently.
- Hovering the sign-in count shows a short breakdown across a few different
  recent time windows, plus a plain reminder of two things that are easy to
  misread: a blank doesn't mean the account has never been used (activity
  tracking only started at a certain point, and nothing from before that can
  be recovered), and a low number doesn't automatically mean low engagement
  (one sign-in stays valid across many visits, so a daily user can
  honestly show a modest count).
- From each row, an admin can turn that login off or back on, with an
  optional short reason.

## How it flows

1. An admin opens the accounts page.
2. They search a name, or switch to the "same name" tab to surface likely
   duplicates.
3. They compare the sign-in history of two look-alike rows.
4. They turn off whichever one looks unused, or leave both if unsure.
5. The still-active account keeps working normally.

## Rules and edge cases

- Sign-in history only counts from whenever this tracking feature was
  turned on. There's no way to see activity from before that, and the page
  says so plainly instead of showing a blank that could be misread as
  "never used."
- A modest sign-in count over a month can be entirely normal for someone who
  uses the tool constantly, since one sign-in stays valid across many
  visits. The page states this plainly rather than letting the number
  be read as an engagement score.
- Grouping accounts by matching name is a hint for a human to check, never
  an automatic decision on its own. It only catches accounts that have a
  name recorded at all, and two different people who happen to share a name
  will show up together too.
- The page deliberately tracks only that a sign-in happened and roughly
  when, along with which of the sign-in options was used (a password, the
  staff sign-in button, or the very first sign-in at account creation). It
  does not track anything more detailed than that, since nothing more
  detailed is needed to answer "which of these two logins is the live one."
- Older sign-in activity is not kept forever; it's rolled off after it's no
  longer needed to compute the recent-activity counts shown on the page.

## What it needs to remember

For every account: when it most recently signed in (kept indefinitely as a
durable fact), and a rolling record of its recent sign-in events (kept only
long enough to compute the counts shown, then discarded), including which
sign-in method was used each time.

## What the screen looks like

```
+--------------------------------------------------+
| Accounts                     [ Search a name... ] |
+--------------------------------------------------+
| All | Same name | Active | Turned off              |
+--------------------------------------------------+
| Name        Role     Last sign-in   Recent  Action |
| A. Mentor   Mentor    3 days ago     12      [Off]  |
| A. Mentor   Parent    (no record)    -       [Off]  |
+--------------------------------------------------+
```

## How to check it works

- [ ] Sign in as a test account, then check the accounts page shows an
      updated "last sign-in" for it and its recent count going up.
- [ ] Use the "same name" tab to find two look-alike rows and compare their
      activity before deciding which to turn off.
- [ ] **Should NOT work:** an account that has never signed in since this
      feature existed should show a clearly labeled blank, not a zero or an
      error that reads as broken.

## Related

- [accounts-disable-account.md](accounts-disable-account.md)
- [accounts-sign-in.md](accounts-sign-in.md)
