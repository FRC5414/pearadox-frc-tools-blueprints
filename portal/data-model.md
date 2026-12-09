# Data model

This is the shape of everything the portal remembers, in plain language. No
table or column names: your AI will pick its own when it builds this. Two
ideas run through all of it. One account is one person's login for life,
but a student's actual membership is a fresh record every season, so
history never gets overwritten and a returning student keeps one login
across many years. And most "did this happen" facts are stored as raw
events (a check-in, a submitted form, a graded attempt); anything that
looks like a running total or a status is worked out fresh from those
events every time, rather than saved separately where it could drift out of
sync with the facts behind it.

## Accounts and people

**Account.** One login. Represents one person's way into the system.
Remembers which role it is (student, parent, teacher, mentor, admin, or
committee member), how it identifies itself at sign-in, whether its email has been
proven, whether it's currently allowed to sign in at all, and the list of
individual extra abilities it holds beyond its role's defaults, including
any narrow abilities a sibling tool granted it. Every other entity below
points back to exactly one account.

**Per-season membership.** Represents a student's participation during one
particular year: their personal and family information as submitted that
year, and their current standing (an active participant or not). A student
who returns for multiple years has one of these per year, all pointing back
to the same account, so their login never changes even though each new
season starts a fresh record.

**Parent link.** Represents that one parent account is allowed to see one
particular student's information. Starts as a request awaiting review and
only becomes active once approved. A single student can have more than one
approved link (one per guardian), and a parent account can hold links to
more than one student.

**Access request.** Represents someone asking for a staff or parent account
after proving their email, before any account exists for them. Remembers
their name, email, which role they think they need, an optional note, and
its status. Once approved, it results in a brand-new account.

**Teacher account.** An account with the teacher role also remembers which
school the teacher belongs to. A teacher has no individual abilities. An
account may also remember an optional alternate email used only for the shared
drive group, and its light or dark appearance choice, so the choice follows the
person across browsers and sibling tools.

Two smaller facts live on the account itself rather than as their own
entities: the list of individually granted staff abilities (a distinct idea
from the role, but just a list attached to the account), and a rolling
record of recent sign-ins alongside one durable "last signed in" date that
never gets dropped.

## Membership requirements, applications, and training

**Requirement.** One thing a student must do this season to remain an active
member: a training, a form, a running hours total, or a plain item a mentor
checks off by hand. Remembers its name and description, what kind of work
satisfies it, which group of students it applies to, which deadline it
shares with other requirements, and whether it's currently active. Links
to a self-assessment or a form if one of those satisfies it.

**Completion.** The record that one student finished one requirement.
Remembers when it happened, an optional score, and who verified it if a
mentor confirmed it by hand. Two kinds of requirement deliberately skip this
record entirely: a running-hours requirement is satisfied by comparing a
live total to a target, and a "pass any few of a set" requirement is
satisfied by counting how many linked self-assessments the student has
actually passed, recounted fresh every time rather than trusted from a
saved record.

**Application form and submission.** A form is a reusable, staff-designed
set of questions; the membership application and the returning-member
project proposal are both just forms built on the same shape. A form
remembers its questions (each with its own prompt, answer type, required
flag, and how it's reviewed), a draft or published status, and its pass
criteria. A submission remembers one student's answers, whether it's still
a draft, and when it was submitted. A form can link to a requirement, so
submitting it both satisfies the requirement and carries the student's
answers. Each time a reviewer sends a submission back for changes, a frozen
snapshot of its answers at that moment is kept alongside it, so a reviewer
can later see exactly what changed between that snapshot and the
resubmission; a submission can collect several snapshots, one per reopen.

**Review.** One reviewer's evaluation of one submission: a score or an
approve/needs-work call per question, a comment per question shown to the
student, an overall note, a separate staff-only note, and an accept, reject,
or undecided call. A submission can have several reviews, one per reviewer.

**Self-assessment and attempt.** A self-assessment is a graded set of
questions a student takes to demonstrate they know something, the graded
counterpart to an ungraded form. It remembers its questions and answer key,
a passing score, a draft or published status, an optional requirement it
depends on finishing first, and an optional older version it replaces. A
student-authored one also remembers who wrote it. An attempt remembers one
person's answers, score, and pass/fail result for one self-assessment; a
person can attempt the same one many times.

**Training day, group, and day plan.** A seasonal, kit-based structure for
group training: a training day is one date, a training group is a small
team sharing one kit for one program that day, a group membership links a
student into a group, and a day plan is what a student who doesn't need a
group is doing instead. Which requirements a training program satisfies is
set once per season and checked live against a student's completions.

**Fee adjustment.** One student's typed amount for a fee requirement (zero is
a waiver). A payment record notes who reported it, the method, the date, and
who confirmed it.

**First-pass read.** Per application or mini project write-up: its place in the
review order, a short summary, a state per answer, a suggested decision,
drafted feedback, and which submitted version was read. Mentor-only, kept
apart from everything a student or parent page can read.

## Season, events, attendance, and hours

**Season.** One year of the team's existence, with a start and end date.
Every calendar entry and every attendance or hours number belongs to
exactly one season, so a new season never overwrites an old one. Also
carries shared settings: where the competition part of the year begins and
ends, and the cutoffs used to rank participation.

**Calendar item.** One thing on a season's calendar: a real meeting (with a
start and end time, whether it counts toward the competition percentage,
and which adults are present) or an information-only note that shows on the
calendar but never counts toward anyone's hours. Meetings can be generated
in bulk from a saved recurring pattern instead of being entered one at a
time.

**Meeting split.** A meeting (and a recurring pattern) may carry one split time
inside its window. It turns one teacher slot into two. It never changes
student hours.

**Season teacher.** A plain name on a season's teacher list, optionally linked
to a teacher account (a teacher may never have a login). One teacher entry per
account per season.

**Teacher assignment.** One teacher's claim on one meeting: either the whole
meeting (both halves, if split), one half, or admin-set free-form times, plus
whether the teacher or an admin made it, and when. One per teacher per meeting.

**Season calendar settings.** One record per season holding the date teacher
counting starts, each teacher's target share of the season's meeting time, and
the dates where the print page's build and competition portions begin. Missing
means defaults.

**Competition.** A named, multi-day trip on a season's calendar: how many
teachers must stay overnight each night, and the extra credit for each night a
teacher stays. Its days are information-only calendar items pointing back to
it. Its nights are worked out from the days, never stored. Three kinds of
sign-up hang off it: **full event** (one per teacher), **single day** (one per
teacher per day), and **night** (one per teacher per night), each remembering
whether the teacher or an admin made it and when. Credit per day is worked out
from the day's length, never stored.

**Event, event member, and event volunteer.** An event is one specific
happening the team travels to, hosts, or runs: a competition, a camp, or
the end-of-season banquet. It remembers its type (which decides what
paperwork applies), its dates, and, for overnight events, its hotel rooms.
An event member is a student on that roster with their checklist progress
and any room assignment; an event volunteer is a traveling adult, either a
staff mentor or a parent chaperone.

**Sign-up event, session, and entry.** A "raise your hand for a spot"
structure: a sign-up event is the overall activity, with an optional
training requirement that must be finished first; a session is one specific
date and capacity within it; an entry is one student's relationship to one
session (interested or confirmed), when they expressed interest, and when
they finished the requirement, if any.

**Poll and response.** A poll asks a question to a group with a deadline. A
food poll asks for a meal choice and can belong to a specific event or stand
alone against a calendar date; an interest poll asks for a ranked list of
choices. Each poll remembers its audience, choices, and deadline; a
separate response remembers who answered and what they picked.

**Banquet registration.** One family's or staff member's sign-up for the
end-of-season banquet: who's attending, each person's meal choice, and
payment status. A family shares one registration even with multiple
students attending.

**Attendance record.** One visit: someone checking in and, later, checking
out at the team's workspace. This is a raw fact, not a computed number; hour
totals are always worked out from these records combined with the season's
calendar, never stored separately.

**Hours submission.** One student's claim to volunteer participation
outside a regular meeting, either outreach work or mentoring another team.
Remembers the event name as typed, when it happened, hours claimed, a short
explanation, who can vouch for it, a proof photo for mentoring, and its
review status.

**Event registry entry.** One real, recurring event in the team's single
shared list (a specific parade, a camp, a competition), used to group the
many different free-text spellings that show up on hours submissions, and
shared with the team's other tools so everyone points at the same list
instead of keeping separate copies.

**Pod.** A season's small build group: a name, a kind (competition robot,
support robot, non-robot team), seats per role and seat type, its mentors, and
a release switch. A student has one primary seat, at most one secondary seat,
a few "willing to" tick boxes, optional extra pods, and optional jobs (lead,
double duty). A log records every pick, move, and job change.

**Timeline row.** A phase or milestone in a pod's plan: planned start and end,
optional actual start and finish, a done-when line, the rows it waits on, and
blocked date ranges with a reason, an optional row that caused them, and a
note. Robots are named groups built from pods. Shaded date ranges mark breaks
and long meetings.

**Competition answer and pick.** Per poll, each student gives one of four fixed
answers per competition. Staff add picks and core marks per poll, a soft cap
and a linked event per competition, and a log of changed answers.

**Volunteer list, spot, and assignment.** A list (season, open or closed, draft
or published) holds spots (date, how many people, times, pairing, whether
they eat with the team). An assignment is a person or a named guest holding a
place, with withdrawal and no-show history. Coordinators per list, templates,
and per-person contact preferences are kept too.

**Mentoring interval.** The start and stop of a student's mentoring time on a
mentoring event, where it came from (kiosk or phone), and whether it was real
or a trial.

## Staff tools and operations

Most of what staff tools touch is just the entities above, read a different
way. A handful of entities exist only for staff-side features:

**Report catalog entry.** A definition rather than data someone entered: a
report's name, which permission unlocks it, and which shared filters apply.
It stores nothing about people, only reads from whatever the underlying
feature already tracks.

**Slack membership record and digest run record.** One tracks a team
member's relationship to the team's group-chat app: invited or not, member
or not as of the last check, and whether they were deliberately removed
rather than never having joined. The other is a diagnostic trail for
scheduled background jobs (the weekly chat summary, the daily database
keepalive): when each one ran and what happened, so a person can tell
whether a scheduled job actually fired.

**Vocabulary game term, round, and topic progress.** A term is one word or
phrase in the game's question bank, kept even after retirement since old
rounds still reference it. A round is one played game: its running score,
which terms it has already asked, and how it ended. Topic progress is one
player's current difficulty level in one topic, carried forward so a
returning player resumes where they left off. The public, logged-out demo
keeps no round or progress records at all.

**Alumni record.** Not a separate record on its own, but a graduated
member's history gathered across every season they were on the team and
shown as one row: which seasons, their most recent contact details, and
their guardians' contact details across those seasons.

**Kiosk event, photo, and device.** A kiosk event is one special event (a
demo, a camp day, a pipeline meeting) the on-site attendance kiosk can offer
as a scan-in option, and whether time there should count toward a specific
kind of hours. A kiosk photo is one submitted photo meant to appear next to
a person's name on the kiosk screen, with its own review status. A kiosk
device is one physical machine, tracked on its own since it's shared
equipment, not linked to any one person.

**Roster group.** A named, shared set of students, each member held by student
number so a group spans seasons and can filter past rosters.

**Saved driving run.** Which driver, which board, how many units they finished,
penalties, the score the portal computed, whether it sat near the plausibility
floor, and a single-use start slip so one run cannot be saved twice.

## How it all connects

```
                          +-----------+
                          |  Account  |
                          +-----------+
                           |    |    |
                (student)  |    |    | (parent)
                           v    |    v
             +----------------+ | +--------------+
             | Per-season     | | | Parent link  |----> Per-season
             | membership     | | +--------------+      membership
             +----------------+ |
                |   |   |   |   |
                |   |   |   |   +--> Attendance record (raw check-in/out)
                |   |   |   |
                |   |   |   +------> Hours submission --(grouped by)--> Event
                |   |   |                                                registry
                |   |   |                                                entry
                |   |   +----------> Event member --(belongs to)--> Event
                |   |
                |   +--------------> Sign-up entry --> Session --> Sign-up event
                |
                +------------------> Completion --> Requirement
                                          |               |
                                          |    (optional link to one of)
                                          |               v
                                          |     Application form --> Submission --> Review
                                          |               or
                                          +-----> Self-assessment --> Attempt

                          Poll <-----------------answered by---------------- Response
```

Access requests, permission grants, and the staff-only operational entities
sit off to the side of this main flow, supporting the system without being
part of a student's core membership story.
