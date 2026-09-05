# Accounts, roles, permissions, and single sign-on

The portal is the account system for every tool. This file describes how
accounts work and how six other apps recognize a portal sign-in, so that a
student signs in once and never creates a second account. If you are building
one tool alone, read
[building-one-tool-standalone.md](building-one-tool-standalone.md) instead.

## Accounts and roles

Every person has one account with one **role**: student, parent, mentor,
admin, or committee member. The role decides which side of the portal they see
(a student's to-do list, a parent's view of their students, the admin side).

- **Students** register themselves and verify an email address before the
  account is fully active. A student's membership is tracked per season in a
  separate record, so a returning student keeps one account across years.
- **Parents** register with their own email and ask to be linked to a student.
  A mentor approves the link. Each guardian registers independently; the tool
  never creates a second parent account on someone's behalf.
- **Mentors and admins** sign in with Google, matched to the email a mentor
  entered for them. There is no password to forget or share.
- **Committee members** are supporters who get specific permissions only.

## Permissions are labels, not roles

Mentors do not all see everything. Each account carries a **list of permission
labels**, and every sensitive page or action checks for a specific label:
"verify fees", "view contact info", "review applications", "manage the
roster", and so on. Admins bypass every check. New mentors get a small default
set; an admin grants the rest one label at a time on the accounts page.

Two rules make this scale across tools:

1. **The portal's list of permission labels is the single source of truth.**
   When a sibling tool needs a new label (say, "manage grants"), the label is
   added to the portal's list first and the sibling tool carries a copy of the
   exact same words. A test in each repo fails if the copies drift.
2. **Sibling tools grant their own student sub-roles from their own roster
   pages.** A parts fabricator, a grants member, a media contributor, a
   schedule lead: these are labels on the same list, but a mentor grants them
   inside the tool that uses them, not in the portal. This is the one place a
   sibling tool is allowed to write to the shared account record, and it may
   write only its own labels. Everything else about an account is the portal's
   to change.

## Single sign-on: how six apps share one sign-in

The tools live on subdomains of the team's domain (one each), and the portal
sets its sign-in cookie for the **whole domain**, so every subdomain receives
it. Each tool:

1. Verifies the cookie with a secret it shares with the portal. The cookie
   contains the account's id, username, role, and a couple of flags; nothing
   sensitive.
2. If there is no valid cookie, redirects the visitor to the portal's login
   page with a "return to" address, and the portal sends them back after
   sign-in. The portal only ever returns visitors to the team's own
   subdomains, never to an arbitrary address.
3. Reads the account's current role, permissions, and standing from the shared
   database on every request that needs them, rather than trusting anything
   stale in the cookie.
4. Never writes the cookie itself. Only the portal signs people in and out.

The cookie's exact shape is a **contract** between the portal and every
consumer: change it in one place and five apps break in production. Each repo
has a test that checks the cookie format against the same fixture, so a change
fails a test in every repo before it ships. Copy that idea even if you copy
nothing else.

## Standing: the rule that revokes access automatically

Every sibling tool blocks a **student** unless the student is in good standing
for the active season: a membership record exists, its status is active, and
the student is not on a deadline hold. Staff pass by role. The check reads the
same shared records the portal writes, so when a student misses a deadline in
the portal, they lose access to the parts tracker, the grants tracker, and the
rest with no per-app step, and get it back the same way when a mentor clears
the hold.

Design details worth copying:

- The check **fails open**: if the database read errors, the student gets in.
  A tool that locks everyone out during a database hiccup is worse than one
  that briefly lets a held student in.
- The active season is a setting the portal owns, cached for a few minutes in
  each app.
- Roster pages in each tool hide students who missed deadlines by default
  behind a "met / missed / all" toggle, and use the same words the portal uses
  ("missed deadlines" versus "inactive"), so a mentor sees one vocabulary
  everywhere.

## Why we did not use the database vendor's built-in sign-in

At the time, the built-in option required email verification and the team had
not collected reliable emails. We wrote our own: usernames and hashed
passwords in our own account table, a signed session cookie, Google sign-in
for staff. It has worked, and it means the roster is ours to shape. If you are
starting fresh and building one tool, the vendor's built-in sign-in is the
easier path; see the standalone file.

## What to tell your AI

- "Accounts have a role and a list of permission labels. Check labels, not
  roles, for anything sensitive. Admins bypass."
- "Students sign in with a password; staff sign in with Google."
- If building several tools: "The portal sets a signed cookie for the whole
  team domain. Every other app verifies it, redirects to the portal to sign in,
  and reads role, permissions, and standing from the shared database on each
  request. Write a contract test for the cookie shape in every app."
- "A student who is not in good standing for the active season is blocked from
  every tool except the portal. Fail open on read errors."
