# Disabling an account

**Who uses it:** admins (act on it); it affects the person whose login is
turned off
**Part of:** Portal
**Builds on:** [accounts-sign-in.md](accounts-sign-in.md)

## Why it exists

One person can end up with two logins: a mentor who is also a parent, a
family that registered twice with two different email addresses, or a bulk
import that created an account nobody actually uses. Every time someone
picks a person from a list (adding a traveler to an event, linking a
family), both logins show up under the same name and the wrong one keeps
getting chosen, so messages and forms end up going to an inbox nobody
checks. Truly merging two accounts into one is a bigger, riskier change
since their data is scattered across many tables. Turning the extra one off
is the safe, reversible fix for the everyday symptom: picking the wrong
login.

## What it does

- An admin can turn a login off from the accounts page.
- A turned-off login can no longer sign in, by any method: password, its own
  reset link, or the staff sign-in button.
- A turned-off login disappears from every "pick a person" list across the
  whole system, so it can't be freshly added to an event, linked to a
  family, or chosen anywhere else.
- Nothing else changes. Every record that account already owned (event
  sign-ups, form answers, poll responses) stays exactly where it is.
- Someone already signed in when their account is turned off stays signed
  in until that sign-in naturally expires on its own. This is not an
  instant kick, and it is not a substitute for changing someone's password
  if they need to be locked out right away.
- Turning an account back on is the same action in reverse, with an
  optional short note kept for the next admin explaining why it was turned
  off.
- A couple of admin screens deliberately keep SHOWING a turned-off account,
  marked as such rather than hidden, specifically so the admin fixing a
  duplicate can still see and compare both logins side by side.

## How it flows

1. An admin opens the accounts page and finds the person, possibly using a
   filter that groups accounts sharing the same name.
2. They pick the extra or wrong login, turn it off, and optionally leave a
   short reason.
3. That login can no longer sign in and disappears from every picker in the
   system.
4. If it turns out to be the wrong one, the admin flips it back on from the
   same place.

## Rules and edge cases

- Turning a login off is independent from whether a student is currently an
  active team member. Those are two separate ideas even though both can
  result in "this person can't do certain things right now," and mixing
  them up would make either concept harder to reason about.
- Because a sign-in stays valid for a while once issued, an already-open
  browser session for a just-disabled account keeps working until it
  naturally expires. For an immediate lockout, the password also needs to
  be changed.
- Resetting the password of a turned-off account does nothing: the
  password-reset flow checks the same off switch before sending anything.
- Every sibling tool that trusts this system's sign-in cookie inherits the
  effect automatically. None of them needs its own copy of the on/off
  switch, because refusing to issue a session here is what keeps a retired
  account out of all of them.
- Grouping accounts that "look like duplicates" by matching name is a hint
  for a human to review, never an automatic action on its own. An account
  with no name on file at all is never grouped this way, and two different
  people who happen to share a name will show up together too.

## What it needs to remember

For each account: whether it is currently turned off, who turned it off,
and an optional short free-text reason.

## What the screen looks like

The accounts page lists every login with a way to filter down to likely
duplicates, and a turn-off action per row.

```
+--------------------------------------------------+
| Accounts                     [ Search a name... ] |
+--------------------------------------------------+
| All | Same name | Active | Turned off              |
+--------------------------------------------------+
| Name          Role     Status        Action        |
| A. Guardian   Parent   Active        [Turn off]     |
| A. Guardian   Parent   Turned off    [Turn back on] |
+--------------------------------------------------+
```

## How to check it works

- [ ] Turn off a duplicate login: it can no longer sign in, and it no
      longer appears when searching for a person to add to an event.
- [ ] Turn it back on: it works again and reappears in the picker.
- [ ] **Should NOT work:** requesting a password reset for a turned-off
      account should send nothing and give no indication that the account
      exists.
- [ ] **Should NOT work:** turning an account off should never remove that
      person from an event or record they were already added to; that stays
      a separate, deliberate action.

## Related

- [accounts-sign-in.md](accounts-sign-in.md)
- [accounts-admin-accounts-page.md](accounts-admin-accounts-page.md)
- [accounts-view-as.md](accounts-view-as.md)
