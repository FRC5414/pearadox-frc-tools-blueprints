# Membership requirements and the to-do list

**Who uses it:** students, parents, mentors, admins
**Part of:** Team Portal
**Builds on:** nothing

## Why it exists

Before this existed, the team tracked "what does each student still owe before they can
participate" across a patchwork of spreadsheets and paper forms, and nobody could answer
"who is behind on the trainings due this month" without manually cross-checking several
lists by hand. This feature is a single, per-season checklist system: the team defines a
list of requirements (things a student must do to stay an active member), each with its own
due date, and the portal computes, for every student, exactly what is done, what is left,
and how that changes as work comes in from self-assessments, forms, hours logs, and mentor
sign-off.

## What it does

- Staff define a list of requirements for the season: a name, a description, what kind of
  work satisfies it (an assessment, a form, a logged-hours total, or a plain checkbox a
  mentor ticks by hand), who it applies to (everyone, first-year students only, or returning
  students only), and a due date.
- Requirements with the same due date are grouped into one **deadline group** (for example,
  "everything due by the first team meeting"). A student's checklist and a mentor's progress
  view are both organized by these groups, each labeled with its own due date and a count of
  days left.
- A student sees a personal to-do list: what still needs doing, grouped by deadline, with a
  link straight to the assessment, form, or instructions for each open item, and a running
  percentage for each deadline group.
- A parent sees the same checklist for each of their linked students, read only.
- A mentor sees a progress grid: one row per student, one column per requirement, showing
  who is done, who is not, and who submitted something that needs to be redone.
- Items that require reaching a running total (like a certain number of volunteer hours) show
  live progress ("6 of 15 hours") instead of a flat done/not-done state.
- Items that let a student pass any few out of a larger set (an "any 3 of these 10
  self-assessments" style requirement) show progress as "1 of 3 passed" rather than looking
  finished after a single pass.
- A requirement can have a future start date; it appears on nobody's checklist as owed until
  that date arrives, and it never drags down anyone's percentage before then.
- Anything finished after its due date still counts, but it is marked "done late" everywhere
  a mentor or the student can see it, instead of being rejected outright.

## How it flows

1. A mentor with the right permission creates or edits a requirement: its name, what
   satisfies it, who it applies to, and its due date. Saving it assigns it to the deadline
   group that shares that due date (or starts a new group if none shares it yet).
2. A student logs in and sees their to-do list, sorted by the nearest deadline first, with
   the items that do not apply to them (for example, a returning-student-only item shown to
   a first-year student) left off entirely.
3. The student does the work: takes a self-assessment, fills out a form, logs hours, or (for
   a plain checkbox item) does something offline that a mentor later confirms.
4. The moment that work is recorded, every screen that shows completion, the student's own
   list, their parent's checklist, and the mentor's grid, updates to agree with each other.
5. As a deadline gets close, the student's checklist and dashboard show a countdown next to
   that deadline group. See `requirements-deadline-reminders.md`.
6. If a due date passes with items still undone, a mentor can act on it. See
   `requirements-deadline-holds.md`.

## Rules and edge cases

- **There is exactly one place that decides whether something counts as done, and every
  screen has to ask it.** Early on, six different screens each computed "is this done" with
  slightly different rules, and a student's own checklist disagreed with what their mentor
  and parent saw for the same student on the vast majority of active students. The fix was to
  centralize every completion rule (does it apply to this student, has it opened yet, is it
  actually complete, is a resubmission needed) in one place that every surface calls, with an
  automated check that fails if any screen tries to compute completion on its own by reading
  the raw records directly.
- **A deadline group is a batch of requirements that share one due date, not a stage in a
  process.** The date lives on each requirement; the group is just "everything due on this
  date." Moving a season's deadlines is then a handful of date edits, not a redesign. Nothing
  technical stops someone from editing one item's date out of step with the rest of its
  group, so it is worth a periodic check that a group has not silently drifted onto two
  dates. An unrecognized or not-yet-assigned group still renders under a generic "Other"
  heading rather than making the item disappear; a vanished requirement is worse than an
  oddly labeled one.
- **A requirement that has not "opened" yet does not count against anyone.** It can still be
  visible (so students know it is coming), but it is excluded from every percentage and
  completion count until its open date arrives. This means a percentage can legitimately drop
  the day a new requirement opens, on every screen, for everyone, consistently.
- **A record showing "done" is a cache of a real, more durable fact, not the fact itself.**
  For an assessment-backed requirement, the durable fact is "did this student ever pass a
  linked assessment," not "is there a completion row." A completion row can be missing for
  reasons that have nothing to do with whether the work was done (the assessment was linked
  to the requirement after the student passed it, or a profile change cleared old records to
  force a fresh submission). Deriving completion from the durable fact every time is what
  keeps a real pass from ever silently reading as incomplete.
- **"Any N of a larger set" requirements must be recounted, never just checked for a record's
  existence.** If a student can satisfy one requirement by passing any 3 of 10
  self-assessments, and the system only checks whether a completion record exists at all,
  then passing just one of them can wrongly mark the whole requirement finished. Always
  count how many DISTINCT items were actually passed, on every screen, every time. A
  mentor's manual override (a documented exception, a waiver) always wins over that
  automatic recount, so a system recheck never silently un-does a human decision.
- **A late completion still counts, but is marked.** The team's policy is warn, not punish:
  finishing an item after its due date does not lock a student out of credit, but shows a
  "done late" indicator to the student and staff, computed by comparing the completion's
  local calendar date to the due date; a later resubmission after a mentor requests changes
  never changes the original on-time-or-late verdict.
- **All deadline math runs in the team's own time zone, using calendar dates, never the
  server's raw UTC clock.** A due date is effectively "end of that calendar day in the
  team's local time." A naive UTC comparison can flip a countdown or an overdue flag to the
  wrong day, hours before or after the real deadline, right when it matters most.

## What it needs to remember

- **A requirement**: its name, a description, what kind of work satisfies it, which group of
  students it applies to, which deadline group it belongs to, an optional not-open-yet date,
  an optional total needed for a running-count item, and whether it is currently active.
- **A completion**: one record per student per requirement, when it was finished, an
  optional score, and who (if a mentor) verified it by hand.
- **A running-hours total**: separately tracked contribution records (the team's hours log,
  outside this file) that this feature reads to compute progress toward an hours-based
  requirement, without needing its own completion record.

## What the screen looks like

The student to-do list groups items under their deadline, each heading showing the due date
and a countdown; the mentor progress grid is a spreadsheet-style table for one deadline group
at a time.

```
+--------------------------------------------------------+
| Due by Oct 3 - 12 days left                    4 of 6   |
+--------------------------------------------------------+
| [x] Safety orientation                    Done          |
| [x] Team handbook self-assessment         Done late     |
| [ ] Volunteer hours              6 of 15 hours logged   |
| [ ] Program training              Start ->              |
+--------------------------------------------------------+

+--------------------------------------------------------+
| Progress: Due by Oct 3                    [Copy emails] |
+--------------------------------------------------------+
| Student        | Safety | Handbook | Hours  | Training |
| A. Lovelace      |   OK   |   LATE   |  6/15  |    -     |
| G. Hopper        |   OK   |    OK    | 15/15  |    OK    |
+--------------------------------------------------------+
```

## How to check it works

- [ ] As a student, confirm your to-do list only shows items that apply to your year group.
- [ ] Complete one item and confirm it disappears from your to-do list and shows done on the
      mentor's progress view for the same student, immediately.
- [ ] As a mentor, confirm a student's own checklist and your progress grid always agree on
      whether the same item is done. They should never disagree.
- [ ] Confirm a requirement with a future open date is not counted against anyone's
      percentage until that date arrives, and complete an item after its due date to confirm
      it is marked done but flagged late, rather than rejected.
- [ ] Negative check: a requirement that does not apply to a student's year group should
      never appear on that student's list, even if a mentor tries to complete it for them.

## Related

- `requirements-deadline-reminders.md`: nudging students who are behind before a deadline.
- `requirements-deadline-holds.md`: what happens when a deadline passes with items undone.
- `requirements-fee-waiver-verification.md`: narrower mentor permissions for one kind of
  checkbox item.
- `training-self-assessments.md`: the assessment engine this feature reads completion from.
- `../data-model.md`, `../roles-and-access.md`
