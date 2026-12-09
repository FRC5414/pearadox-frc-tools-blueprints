# The Portal

The account system and front door for students, parents, and mentors: who is
on the team this season, what each student still owes to be a member, and the
admin side that runs the team year.

[![Student home dashboard with requirements to-do list](previews/01-student-dashboard-todo.png)](previews/01-student-dashboard-todo.png)

*The student dashboard: a welcome card with deadline-cohort progress bars,
countdown chips, a missed-deadline hold banner, and the requirements to-do
list grouped by cohort. Mockup with invented data;
[more screens](#what-it-looks-like) below.*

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
- **Teachers**: a narrow account for the supervising teachers: look up
  students, sign up for meetings and competition days, and see their share.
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
| **Accounts and access** | Registration, sign-in, parent linking, roles (including a fenced-in teacher role), granular permissions, view-as, the Tools hub | First. Everything depends on it |
| **Membership requirements** | A per-season checklist with deadlines, completion tracking, season fees, a readiness view, reminders, and holds that revoke access everywhere until cleared | Second. This is the portal's reason to exist |
| **Applications and training** | A form builder for the student application, rubric review with a mentor-only first pass that orders the queue, a one-day release of decisions with a letter per family, quizzes with question pools, self-assessments, training days | Third |
| **Season, events, and sign-ups** | The meeting calendar with competitions and teacher sign-ups and spreadsheets, competition travel rosters and hotel rooms, event sign-ups with capacities, interest polls, food polls, competition interest and travel team selection, small build groups (pods) with build timelines, parent volunteer spots | When the season needs them |
| **Attendance and hours** | Every student's shop hours from the kiosk, outreach and mentoring hours submitted with proof and approved by a mentor, the shared event registry | With the kiosk |
| **Staff tools** | The admin dashboard, a reports hub gated report by report, roster import and roster groups, Slack sync, a Tag in Slack control that chases exactly who is missing something, Driver Trainer score boards, alumni, backups | As mentors ask |

The `features/README.md` file lists every feature file, marked core or nice to
have.

## What it looks like

These are illustrative mockups built with invented data, not screenshots of the
live tool. [previews/](previews/) holds every image and the HTML page each one
was rendered from, which you can open in a browser.

| [![Attendance and hours](previews/02-attendance-and-hours.png)](previews/02-attendance-and-hours.png) | [![Parent view](previews/03-parent-travel-checklist.png)](previews/03-parent-travel-checklist.png) |
|---|---|
| **Attendance and hours.** Season summary tiles, the per-meeting attendance table, and the TIGERs and mentoring hours summary. | **Parent view.** A linked student's progress and attendance, event sign-ups, and a travel event's checklist for the form, fee, and food poll. |
| [![Training quiz](previews/04-training-quiz-in-progress.png)](previews/04-training-quiz-in-progress.png) | [![Training progress grid](previews/05-training-progress-grid.png)](previews/05-training-progress-grid.png) |
| **Training quiz.** A student mid-attempt on a self-assessment, with the answered count and a Submit button that unlocks once every question is answered. | **Training progress grid.** A mentor's view of every student's progress across training topics. |
| [![Application review](previews/06-application-review-rubric.png)](previews/06-application-review-rubric.png) | [![Accounts and permissions](previews/07-accounts-permissions.png)](previews/07-accounts-permissions.png) |
| **Application review.** A mentor scoring a student application against a rubric. | **Accounts and permissions.** The admin screen for granting roles and permission labels. |
| [![Reports hub](previews/08-reports-hub.png)](previews/08-reports-hub.png) | |
| **Reports hub.** The admin screen for opening each report, gated one at a time. | |

<p align="center"><a href="previews/01-student-dashboard-todo-phone.png"><img src="previews/01-student-dashboard-todo-phone.png" alt="Student dashboard on a phone" width="200"></a> <a href="previews/02-attendance-and-hours-phone.png"><img src="previews/02-attendance-and-hours-phone.png" alt="Attendance and hours on a phone" width="200"></a> <a href="previews/03-parent-travel-checklist-phone.png"><img src="previews/03-parent-travel-checklist-phone.png" alt="Parent view on a phone" width="200"></a> <a href="previews/04-training-quiz-in-progress-phone.png"><img src="previews/04-training-quiz-in-progress-phone.png" alt="Training quiz on a phone" width="200"></a><br><em>On a phone, left to right: the student dashboard, attendance and hours, the parent view, and a training quiz in progress.</em></p>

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

- **Roles are coarse; permissions are fine.** A handful of roles decide which side of
  the site you see. Dozens of permission labels decide what a mentor can do
  there. Admins bypass all checks. A newer, narrower role (teacher) is kept
  outside the staff roles and fenced to a short list of pages. See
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
6. [previews/](previews/): every mockup as an HTML page you can open in a
   browser, plus its PNG render, all invented data.

## If you only want the idea

Take the two paragraphs at the top and the design decisions, tell your AI what
your team's requirements actually are, and let it design the rest. The single
most valuable part to keep is the requirements engine with automatic holds; the
rest of the portal grew around it.
