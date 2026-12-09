# How we built it

## The stack

One web application, on a free hosting plan that deploys automatically
whenever new code is pushed, sitting in front of one shared Postgres
database hosted by the same kind of managed database service (we used
Supabase; any hosted Postgres works). Students and parents sign in with a
password; staff sign in through a Google sign-in button, so staff never
need a separate password to remember or reset. All of it runs on Next.js,
a full-stack web framework, with Tailwind for styling.

## Decisions worth copying

**A custom sign-in instead of the hosting service's built-in one.** The
managed database's own authentication add-on assumes everyone can receive
verification email right away, and requires an email address up front.
Building a small, custom sign-in system instead meant students could get
an account before proving an email address, with verification handled as
its own separate step. If your team's students all reliably receive email
from day one, the vendor's built-in auth system is simpler and worth
using directly.

**One signed cookie for the whole team domain.** Signing in sets a secure
browser cookie scoped to the team's whole web domain, not just the one
subdomain someone signed in on. Every other tool the team runs, as long as
it lives on a subdomain of the same domain, recognizes that same signed-in
cookie and treats the person as already logged in. This is what lets a
family of small, separate tools feel like one product without a shared
login server: one cookie, one shared secret to check its signature, and
every sibling tool reads the same account information out of it.

**Permissions as labels, not more roles.** Rather than inventing a new role
for every combination of abilities a mentor might need, the system keeps a
handful of broad roles and hangs a list of individual ability labels off
each staff account. Adding a new gated feature is one new label, not a new
role definition, and two mentors with the same role can have completely
different access.

**Requirements as data, with completion derived, not stored.** A
requirement is a row of configuration (its name, what satisfies it, its
deadline group), not a piece of hard-coded logic, so adding one or moving a
deadline is a form submission, not a code change and a deploy. Whether a
specific student has finished a requirement is worked out fresh, every
time, from the actual records that prove it (a verified fee, a passed
self-assessment, an approved submission) rather than trusted from a
separate saved checkbox that could quietly drift out of sync with those
records. When several different screens used to compute completion with
slightly different logic, their numbers disagreed with each other; routing
every screen through one shared calculation fixed that permanently, and is
the single most valuable habit to copy from this whole project.

**One time zone, stored as plain numbers.** Every timestamp in the system
is stored as a plain count of seconds, not a date-and-time value, and every
place that buckets things by day or checks a deadline uses the team's own
time zone rather than each visitor's browser time zone. This avoids a whole
category of "it's due at midnight, but whose midnight" bugs, especially
around travel and daylight saving changes.

**Page through anything that could grow large.** The hosted database
service silently returns only a bounded number of rows per request. Any
screen that reads something that could keep growing (a full season's worth
of attendance, every student's requirement completions, a large event
roster) has to explicitly fetch it a page at a time. Skipping this doesn't
throw an error, it just quietly returns an incomplete answer, which is a
much worse failure mode than a crash. Build the paging habit in from the
very first list screen, not after the first time it silently drops data.

**One registry drives the reports menu.** Every report in the staff
reporting area is one entry in a single shared list: its name, which
ability unlocks it, and how it filters the roster. The menu, the sidebar,
and the permission check all read from that one list, so adding a report
is one new entry rather than three places to remember to update.

**Keep every surface that shows the same data in sync.** The same piece of
information (a food poll, a requirement's status, an attendance total)
often shows up on the student's own view, their parent's view, and a
mentor's view of that student. Before changing how one of those looks or
behaves, check the others that show the same thing, and change them
together in the same piece of work. Prefer one shared piece of interface
reused three ways over three separately built copies that will drift apart
over time.

**Phones first.** Most students, and many parents, only ever open the
portal on a phone. Every student- and parent-facing screen is designed for
a narrow phone width first, with the denser staff-only screens (big grids,
review tables) getting laptop-first treatment instead, since mentors
mostly use one.

**A visible help button and an honest changelog.** Nobody trains students
on how to use this system, so student-facing pages carry a small help
button offering plain-language guidance right there on the page, and a
short, plain-language list of recent changes is shown to students so they
know what's new without anyone announcing it separately.

**Automated checks as a guardrail, not a formality.** A type-checker and an
automated test suite run before code can be committed or pushed, and a
before-going-live checklist (build a working version, run the tests, check
it on a phone-sized screen) runs before every push reaches the live site.
This catches an entire category of "it worked on my machine" problems
before they reach students, especially the kind of silent data-shape bug
that a busy volunteer team would otherwise only find by a parent reporting
it.

**Fence a new role instead of auditing for it.** The first plan for teacher
accounts was to review every page and data call that accepts "any signed-in
person" and decide each one. There were dozens, and each decision would
silently go stale the day someone added another. What worked: keep the new
role out of every staff list, and put a gate at the front door that lets that
role reach a short explicit list of paths and refuses everything else before
any page code runs. The next page anyone adds is closed to teachers by
default, and a test fails if a staff list ever names the role. The same
thinking applies in every sibling tool: admit an explicit list of roles, so a
role invented later fails closed.

**One short list of what an outsider may see, and build every read from it.**
For the teacher roster the safe rule was not "hide the fee column in the
screen" but "never fetch it". One file lists the allowed columns per table,
every teacher read is built from that file, and a test replays the real
loaders against a mock that records every read and fails on any column outside
the list. Anything that must still be computed (is this requirement done?)
gets a narrow mode of the shared rule rather than a copy of it.

**Keep every total in one module.** Teacher totals appear on the teacher's page,
the sign-up page, the admin tab, a print page, and two spreadsheets. They all
call one pure module with no database access. An older, simpler summary (hours and distinct days) was
retired from the admin screen the moment the shared module existed, so the two
could not drift. If the number appears twice, the code that makes it exists once.

**A competition is not a meeting wearing a hat.** The first competition design
copied the spreadsheet: a meeting with two teachers and blank times, then a
typed credit per event and a list of presets. It could not express a load-in
day, a half-day, one teacher going Friday only, or an overnight stay. What
worked was making a competition its own entry made of days, computing credit
from each day's length with a few named cutoffs, and computing nights from the
days instead of storing them. Never store a number you can derive, especially
one an admin would have to keep in step by hand. Mark the days information-only
so every exclusion that already existed (no student hours, no countdown, no
meal strip) applies with no new code.

**When two people can claim the last slot, insert first, then check.** Plan from
what you read, write your own row, read the rows again, and take your own row
back if someone earlier got there. A "check, then write" version loses the race
silently. Order ties by a timestamp the database stamps, never one the browser
sends, so every writer sees the same order.

**A bulk action's preview must run the same code as the bulk action.** The
"sign up by weekday" panel shows a count before confirming. It computes that
count with the same pure functions the server uses, and a test compares the
two. When someone else acts in between, the result line says how many were
skipped and why instead of failing the batch.

**A change to a repeating pattern should not rewrite history.** Setting a split
on a weekly pattern did not touch meetings already generated, on purpose,
because some had teacher sign-ups. An explicit Apply button, with a confirm
that says how many will change, how many already match, and that sign-ups are
left alone, was the right shape.

**Keep the same message honest about what the person can do next.** A new
mentor was told to "use the verify banner", on a page that never shows one.
Creating an account and being able to use it are separate events; if the first
happens, build the second (a welcome link) in the same change.

**A client-side cache can show the wrong person.** After "view as" started or
ended, a quick client-side navigation could show the previously viewed person's
page for several seconds. Starting and ending the preview now reload the whole
page, and a test pins it. When a screen's identity changes, do not trust
navigation caches.

**Name people through one helper.** A student's login name is their school ID,
so any label built from "display name or username" printed ID numbers in the top
bar. A single lookup now owns every label, falls back to nothing rather than an
ID, and a different rule for one document (the travel form uses legal names)
lives in its own helper instead of a global switch.

**Store a preference on the account, not the browser.** Dark mode lived in
browser storage, so a school computer that wipes it forgot the choice at every
sign-in, and each sibling tool remembered separately. Saving it on the account
and setting the cookie at sign-in fixed both. Some browsers also delete
script-written storage after a week; a cookie set by the server is not capped.

**Put the rule where every writer must pass it.** Seat limits and "one primary
seat" for pods are enforced by the database, not the screen, so a race, a
staff placement, or a hand-run script cannot break them. The screen only
explains the refusal. Where two people can grab the last spot, insert your row
first, read the rows back, and give yours up if someone got there earlier, with
ties broken by a time the database stamped.

**Let every action ask one function who may do it.** Volunteer lists and pods
route every action through a single access function rebuilt on each request.
Scattered checks are how the coordinator of one list ends up editing another.

**Show "not done" and "not asked" as different things.** The poll response and
Slack activity reports each sort people into four buckets instead of one
"missing" list, because the fix for each is different.

**Never trust a list of people from the browser.** A Tag in Slack request names
a poll or a requirement, and the server works out again who is on it.

**A reported payment counts at once; a waiver counts with no payment.**
Otherwise a mentor's confirmation lag or a waived student holds up progress
bars and deadline holds for nothing.

**Keep planned and actual apart.** Only staff change a pod's plan and the
student lead records what really happened, so the baseline never quietly
drifts to match reality.

**A feedback round trip must not change on-time judgment.** When a mentor asks
for more work, lateness is still judged against the first submission.

**A readiness view must never go green on a failed read.** Unknown is its own
state, and every requirement lands in exactly one group, so a new one cannot be
left out silently.

**Fail soft before a database change lands.** New reads retry without the new
field and new writes answer "needs an update", so code can ship before the
migration has run.

**Keep mentor-only data out of reach, and test it.** The first-pass read lives
in its own storage that no student or parent page may name, and a test fails
the build if one does. It is imported by a person; the portal never calls an AI
model on students' work.

## What the other tools depend on from the portal

Every sibling tool this team built (a parts tracker, a grant tracker, an
outreach archive, an event scheduler, a media library) shares the same
account system rather than each building its own. Concretely, a sibling
tool depends on the portal for:

- **Accounts and sign-in.** The portal is the only place anyone creates an
  account or sets a password; every sibling tool trusts the portal's signed
  cookie instead of asking someone to sign in again.
- **The roster.** Who is currently on the team, and their basic contact
  information, lives in the portal; sibling tools read it rather than
  keeping their own copy.
- **Permissions.** A sibling tool's own staff-side abilities are granted
  from inside the portal's staff permission screen, using the same label
  system described above, so an admin manages every tool's staff access
  from one place. A sibling tool is still free to grant its own narrow
  student sub-roles from its own roster page, using the same account.
- **Standing.** Whether a student is in good standing (not on a
  deadline-miss hold) is a fact the portal owns; every sibling tool checks
  it before letting a student in, so clearing a hold in the portal restores
  a student's access everywhere at once, with no per-tool step.
- **The active season.** Which year is currently "the season" is a single
  setting sibling tools read, so nobody has to configure the same date
  range in five different places.
- **The event registry.** The one shared list of the team's recurring
  events (a specific parade, a specific competition) lives in the portal;
  sibling tools that talk about events point at that shared list instead of
  keeping their own separate spelling of the same event name.
- **Attendance records.** The portal reads a stream of check-in and
  check-out events from a separate on-site kiosk system, so a sibling tool
  that wants attendance data reads it through the portal rather than
  talking to the kiosk directly.
- **Which roles may enter.** Each sibling tool keeps its own explicit list of
  admitted roles and refuses anything else, so a role the portal adds later
  has to be added to each tool deliberately. Teachers are admitted read only.
- **A changelog feed.** Each sibling tool publishes its own short,
  plain-language list of recent changes; the portal collects all of them
  onto one page so a student or mentor can see what's new across every
  tool in one place, without visiting each one separately.

A team building just one of these tools standalone, without a shared
portal, needs to replace each of the above with something of its own: its
own sign-in, its own small roster, its own way of gating staff features,
and its own idea of who's currently allowed in.
