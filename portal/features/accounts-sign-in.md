# Sign-in options for every kind of user

**Who uses it:** students, parents, teachers, mentors, admins, committee members
**Part of:** Portal
**Builds on:** [accounts-registration.md](accounts-registration.md), [accounts-parent-accounts.md](accounts-parent-accounts.md)

## Why it exists

The people using this system fall into two very different groups. Students
and parents are a large, changing population who don't have a team-issued
account of any kind; adult staff (mentors, admins, committee members)
already have a Google account they use every day and are a small, stable
group. Building one identical sign-in flow for both would either be too
heavy for families (a full account-recovery system for a handful of staff)
or too loose for staff (letting anyone with a matching name in). So the
portal treats the two groups differently, on purpose.

## What it does

- Students and parents sign in with a password, typing either their email
  address or (for students) their identifying number.
- Staff sign in with a single "sign in with Google" button instead of ever
  setting a password.
- A student or parent whose email is proven can ALSO use the Google button,
  since the system recognizes their account by that email either way.
- Someone who clicks the Google button but has no account is guided to a
  request form rather than being let in or flatly turned away.
- After signing in, a secure browser cookie is set for the team's whole web
  domain, so every other tool the team runs recognizes the same sign-in
  automatically. Nobody has to sign in twice.
- Arriving at the sign-in page already trying to reach one of those other
  tools shows a short banner explaining that the same team login works there
  too, and sends the visitor back to that tool right after signing in.
- Opening a page while signed out sends you to sign-in with that page
  remembered, so after signing in you land where you were headed (a paper
  QR code or an emailed link works). If you are already signed in when you open
  such a link, you are forwarded straight on.
- Teachers sign in with email and password after an emailed first-time link,
  or with the Google button, and land on their own home page.
- The light or dark appearance follows the account, not the browser, so it
  survives a school computer that wipes its storage and shows up in every
  sibling tool.
- Email sign-in is presented as the preferred option in the interface, but
  the older identifying-number sign-in keeps working indefinitely.

## How it flows

1. Visitor opens the sign-in page.
2. They either fill in the password form, or press "sign in with Google".
3. **Password path:** the server checks the identifier and password
   together and, on success, sends the browser to the right home screen for
   that person's role.
4. **Google path:** the visitor is sent to Google, comes back with a proven
   email address. If that email matches an existing, already-verified
   account, they're signed in. If it matches nothing, they land on the
   request-access form instead.
5. Either way, a secure sign-in cookie is now set, and if the visitor arrived
   trying to reach a different team tool, they're sent back there
   automatically.

## Rules and edge cases

- **Why not just use the identity platform's own built-in accounts system:**
  it insists on verifying an email itself before letting anyone in, and at
  the time this was built the team hadn't even collected emails from
  everyone yet, so that would have locked most students out from day one.
  A lightweight, team-owned password system, with its own separate email
  verification layered on top later, was the workable path.
- Google proves that a visitor owns a given mailbox; it does NOT prove that
  the account tied to that mailbox truly belongs to them (someone could have
  mistyped an email when registering). So Google sign-in only works for an
  account whose email has been separately, actively verified. A match on an
  unverified email is turned away with an explanation, not let through.
- An account that hasn't set a password yet (a brand-new parent account
  before they finish their welcome link, or a staff account meant to be
  Google-only) gets a distinguishing message rather than a generic "wrong
  password", so the person knows what to do next.
- An account that has been turned off (see disabling an account) is refused
  on every sign-in path, with the same clear message no matter which button
  was used.
- **Remembering the page works the same for password and Google sign-in**, and
  the remembered address is carried through the Google round trip and checked
  again when it returns. Parents always go to their own home regardless. Only
  whole page loads are remembered: data calls, form posts, the front page, and
  the dashboard keep a plain sign-in, and a bad or foreign address falls back
  to the person's normal home.
- Someone who arrives already signed in but unverified is still caught by the
  verification gate on the next page.
- Where a sign-in can send someone back to a different team tool afterward,
  that destination is checked against a strict list of the team's own web
  addresses; it will never bounce a visitor off to somewhere else.

## What it needs to remember

Every account remembers which identifiers can be used to find it (a number
for students, an email for staff and parents), whether it currently has a
usable password, whether its email has been proven, and whether it's
currently allowed to sign in at all.

## What the screen looks like

Two cards stacked on one page: password sign-in on top, the staff Google
button below it.

```
+--------------------------------------------------+
| You're signing in to [Other Team Tool]              |
| Uses your regular team account                    |
+--------------------------------------------------+
| Log in                                             |
| Username or email      [______________]           |
| Password               [______________]           |
|                                       Forgot pw?    |
|              [       Log In       ]                |
| Don't have an account? Register as student / parent |
+--------------------------------------------------+
| Sign in with Google                                |
| For mentors and admins, and verified students/parents|
|              [ G  Sign in with Google ]             |
+--------------------------------------------------+
```

## How to check it works

- [ ] Sign in with a valid student number and password: lands on the
      student home screen.
- [ ] Sign in with a staff Google account that already has a matching,
      verified email: lands on the staff home screen.
- [ ] Arrive at sign-in from a link meant for a different team tool, sign
      in, and confirm you're sent back to that tool afterward.
- [ ] Open a deep link while signed out, sign in, and land on that page.
- [ ] **Should NOT work:** signing in with Google using an email that has no
      matching account should land on the request-access form, never
      silently create or grant access to an account.
- [ ] **Should NOT work:** a wrong password should show one generic message
      that doesn't hint whether the identifier or the password was the
      problem.

## Related

- [accounts-registration.md](accounts-registration.md)
- [accounts-request-access.md](accounts-request-access.md)
- [accounts-forgot-password.md](accounts-forgot-password.md)
- [accounts-disable-account.md](accounts-disable-account.md)
- [accounts-staff-activation.md](accounts-staff-activation.md)
- [accounts-teacher-accounts.md](accounts-teacher-accounts.md)
