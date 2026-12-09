# Requesting staff or parent access

**Who uses it:** prospective mentors, committee members, or parents signing
in without an existing account
**Part of:** Portal
**Builds on:** [accounts-sign-in.md](accounts-sign-in.md)

## Why it exists

Staff sign in with a single button tied to their everyday account, but
nobody wants to hand-create every new mentor's login before their very
first visit, and an unrestricted "anyone can just walk in" door is
obviously wrong for a system holding information about minors. A middle
path is needed: let a new person identify themselves, then have an admin
make the actual call.

## What it does

- Someone who tries the staff sign-in button but has no matching account
  lands on a short request form instead of being let straight in or being
  flatly turned away.
- Their email address, already proven by the sign-in step they just
  completed, shows up read-only; they can't type in a different one.
- They enter their name, pick which kind of access they're asking for
  (mentor, committee member, or parent), and can add a short optional note
  explaining who they are.
- Submitting creates a request an admin can see and act on.
- Submitting again with the same email updates the existing request instead
  of creating a second, separate one.
- An admin reviewing the queue can approve it (creating the real account,
  optionally choosing a different role than what was requested) or deny it.
- Once approved, the person's email is marked proven (it came from Google
  itself) and they are emailed that they can sign in with Google.
- The request also records the name Google reports for that account, so a
  reviewer can spot a typed name that does not match (a familiar name on a joke
  address, say).

## How it flows

1. A visitor tries the staff sign-in button with no existing account.
2. They land on the request form, with their email already filled in from
   that sign-in attempt.
3. They fill in their name, pick a role, add an optional note, and submit.
4. They see a confirmation that an admin will review the request.
5. An admin approves or denies it from their queue.
6. If approved, that same sign-in button now works normally for them going
   forward.

## Rules and edge cases

- The request form only becomes reachable right after a real sign-in
  attempt. Nobody can land on it and submit a request claiming an email
  they don't actually control, because the email comes from the completed
  sign-in step, never from a text box the visitor fills in themselves.
- If an account already exists for that email, a new request is refused
  with a message pointing the person to sign in instead.
- Submitting again with the same email while a request is still pending
  updates that same request rather than piling up duplicates.
- This whole flow is rate limited so it can't be used to flood the review
  queue.
- An admin approving a request can assign a DIFFERENT role than the one
  requested; the requester's own guess about their role is only a
  suggestion, not the final word.

## What it needs to remember

For each request: the person's name and email, which role they think they
need, their optional note, and its current status (waiting, approved, or
denied), along with who reviewed it and when.

## What the screen looks like

```
+--------------------------------------------------+
| Request portal access                              |
| Your Google account isn't registered yet.          |
+--------------------------------------------------+
| Email (from Google, read-only): your email address |
| Your name              [______________]            |
| I am a...   ( ) Mentor  ( ) Committee  ( ) Parent   |
| Note for admin (optional) [__________________]     |
|                                                    |
|              [ Submit request ]                     |
+--------------------------------------------------+
```

## How to check it works

- [ ] Attempt the staff sign-in button with a brand-new email: land on the
      request form, not signed in.
- [ ] Submit the form: it shows up in the admin's review queue.
- [ ] Approve it: that email can now sign in normally.
- [ ] **Should NOT work:** someone whose email already has an account
      should be told to sign in instead of being able to file a duplicate
      request for it.

## Related

- [accounts-sign-in.md](accounts-sign-in.md)
- [accounts-roles-and-permissions.md](accounts-roles-and-permissions.md)
- [accounts-staff-activation.md](accounts-staff-activation.md)
