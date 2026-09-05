# The Portal

The account system and front door for students, parents, and mentors: who is
on the team this season, what each student still owes to be a member, and the
admin side that runs the team year.

## The problem it solved

Before the portal, membership ran on a web of Google Sheets and Forms: a
registration form, a fees sheet, a waivers sheet, a quiz form per training
topic, an application form, and a mentor who reconciled them by hand and
chased students in Slack. Nobody could answer "is this student a member yet?"
without opening four tabs, parents had no view at all, and every new season
meant rebuilding the forms. The portal replaced all of it with one place where
a student sees exactly what they still owe, a parent sees their student, and
a mentor sees the whole team.

## Who uses it

- **Students**: register, verify an email, complete requirements (fees,
  waivers, training quizzes, an application, a mini project), submit outreach
  hours, see their attendance, sign up for events, answer polls, play a
  vocabulary game.
- **Parents**: their own account linked to their student after a mentor
  approves; travel forms, payments, and a read-only view of the student's
  progress and attendance.
- **Mentors**: the admin side, with granular permissions so each mentor sees
  only what their job needs.
- **Admins**: everything, including granting permissions and configuring the
  season.

## What it does

The portal is several areas that share one account. Each area is a group of
feature files in [features/](features/), and each can be built without the
others once the account core exists.

| Area | In one sentence | Build order |
|---|---|---|
| **Accounts and access** | Registration, sign-in, parent linking, roles, granular permissions, view-as, the Tools hub | First. Everything depends on it |
| **Membership requirements** | A per-season checklist with deadlines, completion tracking, reminders, and holds that revoke access everywhere until cleared | Second. This is the portal's reason to exist |
| **Applications and training** | A form builder for the student application, rubric review, quizzes with question pools, self-assessments, training days | Third |
| **Season, events, and sign-ups** | The meeting calendar, competition travel rosters and hotel rooms, event sign-ups with capacities, interest polls, food polls | When the season needs them |
| **Attendance and hours** | Every student's shop hours from the kiosk, outreach and mentoring hours submitted with proof and approved by a mentor, the shared event registry | With the kiosk |
| **Staff tools** | The admin dashboard, a reports hub gated report by report, roster import, Slack sync and a weekly digest, alumni, backups | As mentors ask |

The `features/README.md` file lists every feature file, marked core or nice to
have.

## A season in the life

In August an admin imports the roster and configures the season: its
requirements, their deadlines, and which phase each belongs to. Students get a
welcome email and register. Each student's dashboard shows a to-do list with
countdowns. A parent registers, requests a link to their student, and a mentor
approves it. Through the fall, students take training quizzes, mentors verify
fees and waivers as they arrive, and reminder emails go out before each
deadline. A student who misses a deadline goes on hold: the portal says so, and
the parts tracker, grants tracker, and the rest turn them away until a mentor
clears it. In the spring, mentors build travel rosters and hotel rooms for each
competition, parents fill in travel forms and pay, students sign up for
outreach shifts, and outreach hours flow in with photos as proof. All year, the
kiosk feeds attendance into every student's page, and a weekly Slack digest
tells mentors who is falling behind.

## Design decisions that matter

- **Roles are coarse; permissions are fine.** Five roles decide which side of
  the site you see. Dozens of permission labels decide what a mentor can do
  there. Admins bypass all checks. See
  [roles-and-access.md](roles-and-access.md).
- **Membership is per season.** One account, one membership record per year,
  so returning students keep their history and standing resets cleanly.
- **Deadlines have teeth, automatically.** A missed deadline puts a student on
  hold, and every sibling tool reads standing before letting a student in. No
  mentor has to strip access by hand, and clearing the hold restores it
  everywhere.
- **Requirements are data, not code.** Adding a requirement or changing a
  deadline is a form, not a deploy. Completion is derived from the records that
  prove it (a verified fee, a passed quiz, an approved submission), never
  stored as a separate checkbox that can drift.
- **Every report has its own permission.** Contact information, allergies,
  demographics, financial notes, and free-text responses each unlock
  separately, because each has a different reason someone might need it.
- **Time is one zone, stored as seconds.** All deadlines and day bucketing use
  the team's time zone; "midnight" means the team's midnight.
- **Students see a help button on every page** and a plain-language changelog,
  because nobody trains them.
- **Phones first.** Students and parents are on phones. Every one of their
  pages works at a narrow phone width.

## How it fits with the other tools

The portal is the hub. It owns accounts, roles, permissions, the roster, the
active season, standing, and the event registry; every other tool reads them.
It reads attendance from the kiosk, shows a card and a "what's new" feed for
each sibling tool, and grants the mentor-level permission for each sibling
while the sibling grants its own student sub-roles. Details:
[shared/accounts-and-single-sign-on.md](../shared/accounts-and-single-sign-on.md)
and [how-we-built-it.md](how-we-built-it.md).

## What is in this folder

Read in this order:

1. This file.
2. [START-PROMPT.md](START-PROMPT.md): paste into your AI to begin.
3. [roles-and-access.md](roles-and-access.md) and [data-model.md](data-model.md):
   the shape of the whole thing, in words.
4. [features/README.md](features/README.md), then one feature file at a time,
   accounts first.
5. [how-we-built-it.md](how-we-built-it.md) and
   [limitations-and-backlog.md](limitations-and-backlog.md) when deciding what
   to copy and what to do differently.
6. [previews/](previews/): mockups with invented data, for a feel of the
   screens.

## If you only want the idea

Take the two paragraphs at the top and the design decisions, tell your AI what
your team's requirements actually are, and let it design the rest. The single
most valuable part to keep is the requirements engine with automatic holds; the
rest of the portal grew around it.
