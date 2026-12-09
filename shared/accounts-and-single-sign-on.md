# Accounts, roles, permissions, and single sign-on

The portal is the account system for every tool. This file describes how
accounts work and how the other apps recognize a portal sign-in, so that a
student signs in once and never creates a second account. If you are building
one tool alone, read
[building-one-tool-standalone.md](building-one-tool-standalone.md) instead.

## Accounts and roles

Every person has one account with one **role**: student, parent, teacher,
mentor, admin, or committee member. The role decides which side of the portal
they see (a student's to-do list, a parent's view of their students, a
teacher's own section, the admin side). The list of roles, and which page each
role lands on after signing in, lives in one place in the code; every check
asks that list instead of spelling roles out again.

- **Students** register themselves and verify an email address before the
  account is fully active. A student's membership is tracked per season in a
  separate record, so a returning student keeps one account across years.
- **Parents** register with their own email and ask to be linked to a student.
  A mentor approves the link. Each guardian registers independently; the tool
  never creates a second parent account on someone's behalf.
- **Mentors and admins** sign in with Google, matched to the email a mentor
  entered for them. There is no password to forget or share.
- **Committee members** are supporters who get specific permissions only.
- **Teachers** are school staff who chaperone and cover meetings. An admin
  invites them by email; they set a password or use Google. A teacher is
  deliberately **not** a staff role: a teacher session is fenced into a short
  list of pages (their own section, the public schedule, the code of conduct,
  the tools page), and every other page sends them home. Adding a role that
  sits outside "student, parent, or staff" was the change that taught us the
  next rule.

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

## Single sign-on: how the apps share one sign-in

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
4. Never writes the cookie itself. Only the portal signs people in. Each app
   does have a Log out button that clears the cookie, because students share
   school computers and must be able to sign out wherever they are.

Sign-in remembers where you were going: a signed-out visitor who opens a deep
link lands on the login page and, after signing in, on the page they asked
for, not on a generic home page.

## Each app admits an explicit list of roles

Every sibling app keeps its own short list of roles it lets in (students,
teachers, and staff, for most), and **refuses any role that is not on the
list**, the same way it refuses a parent. We first wrote the gate as "anyone
but a parent", and that looked fine until the portal gained a teacher role:
overnight, every sibling app would have let teachers in with whatever a
student or staff member could do, because nobody had decided otherwise. With
an allow list, the next new role is shut out everywhere until someone decides
what it should get, app by app.

Two related habits:

- **A read-only role is enforced twice.** Every app refuses any change a
  teacher tries (one central check turns away every request that is not a
  read), and every permission check also answers "no" for a teacher, in case
  a label was granted to their account by mistake.
- **A new role is not a member.** People pickers, rosters, and directories in
  the sibling apps list students and staff only, so a teacher never shows up
  as someone a part can be assigned to.

## Name people by name, never by login

A student's login is their school ID number and a parent's is their email
address, so any label built from the login ("signed in as ...") printed an ID
number or an address on a shared screen. Every app now has one small helper
that turns an account into a label: a student by their profile name, anyone
else by their display name, and a neutral "no name on file" when there is
none. A login that looks like an ID number or an email address is never the
fallback. Tell your AI this on day one; it is easy to get right at the start
and tedious to hunt down later.

The cookie's exact shape is a **contract** between the portal and every
consumer: change it in one place and every app breaks in production. Each repo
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

## Shared preferences travel the same way

Dark mode is a second, much smaller contract. The portal saves a person's
light or dark choice to their account and also sets a small, non-secret
preference cookie for the whole team domain, and each app reads that cookie
before the page draws, so the theme follows a person from tool to tool with
no flash of the wrong colors. Light is the default and nothing follows the
operating system's setting, because a page that changes on its own confuses
students on shared computers. Only the portal saves the choice; the other
apps just read it and flip the page.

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
- "Each app admits an explicit list of roles and refuses any other role, so a
  role added later is shut out until we decide what it gets."
- "Never show a login as a person's name. Use one helper that names a person
  by profile or display name, with a neutral fallback."
