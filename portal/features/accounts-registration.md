# Student registration with email verification

**Who uses it:** students
**Part of:** Portal
**Builds on:** nothing

## Why it exists

Before this existed, getting a student into the system meant someone typing
their information into a spreadsheet by hand, and there was no way for the
student to prove the email they gave was actually theirs. A student needed a
real account of their own (not a shared family login) that they could set up
themselves in a few minutes, with just enough proof that the email on file
actually belongs to them.

## What it does

- A student signs up with their own identifying number and their own personal
  email address, not a school-issued one (school mail systems often block
  messages from outside senders, so a verification email would never arrive).
- The account is created right away, so the student isn't blocked from
  starting their paperwork while anything else is happening in the
  background.
- A short numeric code is emailed to the address they gave.
- Until that code is entered, the account is limited: it can finish the
  registration paperwork, but nothing else on the site opens up yet.
- The student enters the code on a dedicated verification screen. Getting it
  wrong is allowed a small number of times before they need a fresh code.
- If the student typed their email wrong, they can correct it and get a new
  code, as long as the corrected address isn't already used by someone else
  and isn't a school address.
- Once verified, the account is fully unlocked and stays that way.
- The registration paperwork itself asks the student to check a box
  confirming they are the one filling it out, in addition to agreeing to the
  team's code of conduct.

## How it flows

1. Student opens the registration page and sees a short eligibility notice
   before anything else (who this signup is for).
2. They enter their identifying number and their own email address.
3. The account is created immediately and they're taken into the
   registration paperwork.
4. A verification code is sent to the email in the background. If sending
   fails for some reason, nothing blocks the student from continuing; the
   verification screen tells them plainly if no active code is on file so
   they can request one.
5. At some point (right away or after finishing the paperwork) the student is
   guided to a verification screen, enters the code, and is fully unlocked.
6. From then on, they sign in normally with their number or email.

## Rules and edge cases

- A student can only be blocked from browsing generally, not from finishing
  the registration paperwork itself: the whole point of instant account
  creation is that nobody has to wait on an email to get their information
  in during a busy sign-up period.
- Sending the verification code is treated as "best effort": account creation
  never fails just because an email couldn't be sent. The verification screen
  is written to admit plainly when no code is currently outstanding, rather
  than claiming one was sent when it wasn't.
- Requesting a new code and entering a code are both limited so the flow
  can't be hammered or guessed.
- Decide up front how a new account proves it belongs to the person on the
  roster. Registering a number that is already claimed is refused outright;
  for a number nobody has claimed yet, the safest choice is to send the
  verification code only to an email address the team already has on file
  for that person, rather than to whatever address the form is given.
- Email addresses are always compared without regard to letter case, and
  changing the email on an already-verified account puts it back into an
  unverified state, since the new address hasn't been proven yet.
- A personal email is required from students specifically because school
  addresses are known to block mail from outside senders; a parent's
  registration (a separate feature) does not carry that same restriction.

## What it needs to remember

Each account remembers: an identifying number, the student's email address
and whether that address has actually been proven, and whether the account
is currently allowed past the verification gate. Separately, it remembers a
temporary verification code tied to one account: what the code is, when it
expires, and how many wrong attempts have been made against it.

## What the screen looks like

The registration screen collects two things and gets out of the way. The
verification screen is a single code field with a way to ask for a new one.

```
+--------------------------------------------------+
| Join the team                                      |
| Eligibility notice: who this form is for            |
+--------------------------------------------------+
| Student ID number      [______________]           |
| Your email address     [______________]           |
|                                                    |
|              [ Create my account ]                 |
+--------------------------------------------------+

+--------------------------------------------------+
| Verify your email                                  |
| We sent a code to your email address                |
+--------------------------------------------------+
| Enter code   [ _ _ _ _ _ _ ]                       |
|                                                    |
| [ Verify ]           Didn't get it? [Send new code]|
| Wrong email? [Fix my email]                        |
+--------------------------------------------------+
```

## How to check it works

- [ ] Register with a fresh, unclaimed number and a real personal email: an
      account is created immediately and a code arrives at that address.
- [ ] Enter the correct code: the account unlocks and the rest of the site
      becomes reachable.
- [ ] Enter the wrong code a few times: it fails with a clear message rather
      than silently unlocking.
- [ ] While unverified, confirm the registration paperwork itself still
      opens and can be filled out.
- [ ] **Should NOT work:** registering with a number that is already claimed
      by someone else is refused rather than taking over that account.
- [ ] **Should NOT work:** registering a student with a school-issued email
      address is refused with an explanation, since the code would never
      arrive.

## Related

- [accounts-sign-in.md](accounts-sign-in.md)
- [accounts-parent-accounts.md](accounts-parent-accounts.md)
- [accounts-conduct-and-handbook.md](accounts-conduct-and-handbook.md)
