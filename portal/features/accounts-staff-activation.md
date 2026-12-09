# Staff account activation

**Who uses it:** new mentors, committee members, and teachers; admins who create or approve their accounts
**Part of:** Portal
**Builds on:** [accounts-sign-in.md](accounts-sign-in.md), [accounts-request-access.md](accounts-request-access.md), [accounts-forgot-password.md](accounts-forgot-password.md)

## Why it exists

A new mentor was added by an admin with a Google address and no password. The
mentor pressed "Sign in with Google" and was told to verify their email first.
No email had been sent, the message pointed to a banner staff never see, and
password sign-in said the account was Google only. Every door was shut and
nothing explained how to open one. Creating an account and being able to use it
are two different events, and the portal had only built the first.

## What it does

- When an admin creates a staff account with an email, the person is emailed a
  link to set a password. Completing it also marks the email as proven, so
  Google sign-in works from then on.
- When an admin approves an access request, the account is created with its
  email already marked proven (the address came from Google itself), and the
  person is emailed to say they can sign in with Google.
- An admin can resend the welcome link from the staff permissions page, which
  is also how a stuck account is rescued.
- Staff pages show the same "verify your email" banner students see, when it is
  needed.
- The sign-in error for an unverified account now names something real: use the
  link in the welcome email, or use "Forgot password" with the address.

## How it flows

1. An admin creates the account (or approves a request).
2. The person receives an email with a time-limited link.
3. They set a password; the account becomes verified.
4. They sign in with a password or with Google.

## Rules and edge cases

- **Never auto-verify an address an admin typed.** A typo would hand the
  account to a stranger. With a link, nothing changes until a human at that
  mailbox acts, and the email itself tells the person the account exists.
- **An address that came out of a signed Google sign-in is already proven**, so
  approval can verify it honestly.
- **The email is sent whether or not the admin also typed a password.** A typed
  password is a fallback the admin may read out loud; the link still activates
  the account and may replace it.
- **A staff account with a password and no email** has nothing to verify and
  gets no email.
- **A denial sends nothing.** Whether to email a denied requester is an audience
  question that was left open.
- **These emails are one-to-one account mail**, sent through the shared email
  layer so they are logged and cannot double send. They never go to a list.
- **Teacher invitations use this same machinery**, worded for a teacher.
- **Lesson:** every error message must name an action the person can actually
  take from where they are standing. A message pointing to a banner on a page
  the person can never reach is worse than silence.

## What it needs to remember

A welcome link remembers which account it is for and when it expires. It is
stored only as a hash and can be used once.

## What the screen looks like

```
+--------------------------------------------------+
| Welcome to the team portal                         |
| An admin created an account for you.               |
|        [ Set your password ]   (link expires)      |
| Then you can also sign in with Google.             |
+--------------------------------------------------+
```

## How to check it works

- [ ] Create a test mentor with an email: the welcome email arrives and the link
      sets a password and signs them in.
- [ ] Approve a test request and confirm Google sign-in works at once.
- [ ] Resend the link from the staff page and confirm the old one stops working.
- [ ] **Should NOT work:** Google sign-in with an admin-typed email before the
      link is used; reusing a link after setting the password.

## Related

- [accounts-teacher-accounts.md](accounts-teacher-accounts.md)
- [accounts-roles-and-permissions.md](accounts-roles-and-permissions.md)
