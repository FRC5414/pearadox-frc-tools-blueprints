# Parent accounts and linking to a student

**Who uses it:** parents, admins
**Part of:** Portal
**Builds on:** [accounts-registration.md](accounts-registration.md), [accounts-sign-in.md](accounts-sign-in.md)

## Why it exists

A student's family needs to see travel requirements, sign consent forms, and
answer questions the student shouldn't be the one answering, but a family is
not one person: two guardians in the same household, or in two separate
households, both legitimately need their own way in. Handing a family one
shared login makes it impossible to tell which guardian actually did
something, and quietly linking a new account to a student with no review at
all is an easy way for the wrong person to end up looking at that student's
information. So parent accounts are independent per guardian, and access to
a specific student is something an admin signs off on.

## What it does

- Parent screens (dashboard, checklist, travel form) name a student by legal first
  name; see [accounts-display-names.md](accounts-display-names.md).
- A parent whose students have graduated can be converted in place into a
  teacher account by an admin; the links stay as history and grant nothing
  (see [accounts-teacher-accounts.md](accounts-teacher-accounts.md)).
- A parent creates their own account with their own name and their own
  email address. There is no single "the" family account: each guardian who
  wants access registers separately.
- Registering requires knowing the student's identifying number, and that
  student must already have their own account. A parent cannot register on
  behalf of a student who hasn't signed up yet.
- The parent's email cannot be the same one the student used for their own
  account (this keeps a student's and a parent's identities from getting
  tangled into one inbox).
- Creating the account does not immediately grant access to the student's
  information. A request to link this parent to that student goes into a
  queue for an admin to review.
- The parent sets their own password themselves, through a one-time link
  emailed to them, rather than the account starting with any password
  someone else chose.
- Once signed in, the parent fills out a shared family information form.
  Either guardian can fill it out or update it; it belongs to the family, not
  to one login.
- Until an admin approves the link, the parent sees a plain "waiting for
  approval" notice instead of the student's information.
- A parent can later ask to add another student (a sibling, or a correction)
  to their own account; that also goes through the same admin approval step.

## How it flows

1. Parent opens the parent registration page.
2. Enters the student's identifying number, their own name, and their own
   email address.
3. If that student hasn't registered yet, the parent is told to have the
   student register first; no placeholder link can be created.
4. If the parent's email matches the student's own account email, the
   request is refused with an explanation, since sharing one inbox between
   the two accounts causes real problems later.
5. The account is created (no password set yet) and a link request is
   queued for admin review.
6. The parent receives an email with a link to set their password.
7. They set a password, sign in, and fill out the family information form.
   Their dashboard shows an "awaiting approval" notice in the meantime.
8. An admin reviews the queue, sees which parent(s) are requesting or
   already linked to that student, and approves or leaves the request
   pending.
9. Once approved, the parent's dashboard shows the student's real
   information.

## Rules and edge cases

- **Each guardian registers independently.** Two parents of the same
  student, married or separated, both create their own login and both go
  through their own approval. Neither one's account depends on the other.
- A registration attempt for a student who isn't registered yet is refused
  outright rather than creating a dangling placeholder link.
- A parent's email colliding with their own student's account email is
  blocked before any other check, specifically so the person sees the real
  reason (mixed-up identities) instead of a confusing "account already
  exists" message.
- If the email (or an equivalent existing login) already belongs to someone,
  the person is offered a clear way to recover it (sign in, reset a
  password, or add a student from inside their existing account) instead of
  being silently signed into an account that isn't theirs.
- Someone who is both a staff member and a parent needs two different email
  addresses on the two accounts (or a plain sign-in name on one of them),
  since sharing one email between two accounts breaks email-based sign-in
  and the staff Google button.
- A link request only becomes real access after an admin approves it. Simply
  creating an account, or simply asking to be linked, is never enough on its
  own.

## What it needs to remember

Each parent remembers their own login, their own personal details (things
like their employer or volunteering interests), and a household-level
profile that's shared with any other guardian linked to the same family
(only one shared copy per family, editable by either guardian). Separately,
the system remembers a link between one parent account and one student,
along with whether that link is still waiting for approval or has been
approved.

## What the screen looks like

The registration form on the way in; a review queue for admins on the way
through approval.

```
+--------------------------------------------------+
| Parent / Guardian registration                    |
+--------------------------------------------------+
| Student ID                [______________]        |
| Your first & last name    [______________]        |
| Your email                [______________]        |
|                                                    |
|              [ Create my account ]                 |
+--------------------------------------------------+

+--------------------------------------------------+
| Pending parent link requests                       |
+--------------------------------------------------+
| Jane D.   ->  Student #12345   (also pending: none)|
|               [ Approve ]  [ Leave pending ]        |
| P. Curie   ->  Student #67890   (linked: I. Curie)     |
|               [ Approve ]  [ Leave pending ]        |
+--------------------------------------------------+
```

## How to check it works

- [ ] Register a parent for a student who is already registered: the
      request appears in the admin queue, and the parent's dashboard shows
      an "awaiting approval" notice.
- [ ] Approve that request: the parent's dashboard now shows the student's
      real information.
- [ ] Register a second, different parent for the same student: both
      requests can exist and be reviewed independently.
- [ ] **Should NOT work:** registering a parent for a student who has not
      registered yet should be refused, with no link request created.
- [ ] **Should NOT work:** registering a parent using the exact email
      already on the student's own account should be refused with a clear
      explanation.

## Related

- [accounts-registration.md](accounts-registration.md)
- [accounts-sign-in.md](accounts-sign-in.md)
- [accounts-view-as.md](accounts-view-as.md)
- [accounts-display-names.md](accounts-display-names.md)
