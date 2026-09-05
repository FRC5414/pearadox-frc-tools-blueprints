# Demographics report

**Who uses it:** admins, mentors with report access
**Part of:** Team Portal
**Builds on:** requirements-engine.md

## Why it exists

Grant and sponsorship applications almost always ask for demographic counts: how many
students, how many of each gender, how many from an underserved background, how many from
a lower-income household. Pulling accurate numbers by hand from registration answers and
free-text notes every time a grant came up was slow and error-prone. This feature keeps
one running, correctly-scoped count that a mentor can read off directly when writing a
grant application, and lets an admin exclude a specific student from the count when their
situation calls for it, without touching the raw registration answers.

## What it does

- Registration collects a small set of demographic answers directly from each student
  (gender, race or ethnicity) and, separately, a household question a parent answers during
  their own registration (whether the household qualifies for free or reduced-price school
  meals, used as the low-income signal).
- The report totals these answers, but only counts a student who is both an active member
  AND not specifically excluded from the count.
- An admin can exclude an active student from the demographic count by hand, separately from
  changing their membership status, for a student who is unlikely to actually finish the
  season, so grant numbers stay realistic even while that student is still an active member
  in every other respect.
- A student placed on a deadline-miss hold (see `requirements-deadline-holds.md`) is
  automatically excluded from the count while on hold, and automatically included again the
  moment the hold clears.
- The low-income count can be corrected by an admin for a specific student, overriding the
  parent's registration answer in either direction, for cases where a family's financial
  situation was mentioned in a private note rather than checked on the actual form.
- A separate, anonymized version of the same total counts (no names, no individual
  breakdowns) is available to students themselves so they can quote real numbers while
  drafting a grant application, without exposing anyone's individual answers.

## How it flows

1. Registration collects a small set of demographic answers directly from each student, plus a household question a parent answers separately.
2. The report totals these answers automatically, counting only students who are currently active members and who have not been excluded from the count.
3. An admin can exclude a specific active student from the count by hand, without changing anything else about their membership, for a student unlikely to finish the season.
4. If a student is placed on a deadline miss hold, they are automatically excluded from the count while on hold, and automatically included again the moment the hold clears.
5. An admin can also correct the household income signal for one student, overriding the parent's original answer in either direction, based on something learned in a private note.
6. A mentor with report access reads the numbers straight off the report when writing a grant application.
7. Separately, a student can view an anonymized version of the same totals, with no names or individual rows, to quote real numbers while drafting their own grant application.
8. The counted totals stay current automatically as students' active status and holds change, with nothing to manually re run.

## Rules and edge cases

- **Two separate flags decide who is counted, and they are independent.** Whether a student
  is currently an active member, and whether an admin has chosen to exclude them from
  demographic counts specifically, are two different switches. Changing someone's membership
  status does not automatically flip the exclusion flag, and vice versa; if the student
  returns to active membership later, whatever exclusion value they had before is what
  applies again.
- **A deadline-miss hold is the one thing that flips the exclusion flag automatically.** A
  held student stays an active member in every other respect (see
  `requirements-deadline-holds.md`), so the exclusion flag is the only lever available to
  keep them out of grant counts while on hold; clearing the hold sets it back to included
  without asking.
- **Clearing a hold can override a prior manual exclusion.** If an admin had excluded a
  student for some unrelated reason before that student was later held, clearing the hold
  resets the exclusion flag back to "included" regardless, since the system cannot tell the
  two reasons apart. Whoever clears a hold should double-check that flag.
- **The low-income signal has two layers, and an admin's override always wins.** By default
  it comes straight from what a parent checked at registration. An admin can set an explicit
  override in either direction (count them, or do not), typically after reading a private
  note that never appears in any report. Un-setting the override goes back to following
  whatever the parent's registration answer says.
- **Free-text, staff-only notes never feed a number directly.** A note about a family's
  situation can only ever prompt an admin to set the manual override above; the note's actual
  text never appears in, or influences, the aggregate report on its own.
- **The student-facing version is aggregate-only, permanently.** It must never grow the
  ability to show an individual row, a name, or anything that could identify one student,
  even though it draws from the exact same underlying counted population as the staff
  report.

## What it needs to remember

Per student: the demographic answers collected at registration (gender, race or ethnicity),
a household-level low-income signal answered by a parent, whether an admin has manually
excluded this student from demographic counts, and an optional admin override of the
low-income signal.

## What the screen looks like

```
+--------------------------------------------------------+
| Demographics report (active, counted members: 62)      |
+--------------------------------------------------------+
| Gender:     34 F / 27 M / 1 not answered                |
| Race/eth:   ... breakdown ...                           |
| Low income: 18 of 62 (parent-reported + admin override) |
+--------------------------------------------------------+
| Student roster (admin only)      In count?  Low income? |
| A. Lovelace                          [x]         [ ]      |
| G. Hopper                            [ ]  excluded         |
+--------------------------------------------------------+
```

## How to check it works

- [ ] Confirm the report's total only includes currently active members, not anyone who has
      left the team.
- [ ] Exclude one active student from the count by hand and confirm the total drops by one,
      while that student otherwise still appears normally everywhere else in the system.
- [ ] Place a student on a deadline-miss hold and confirm they drop out of the demographic
      count automatically; clear the hold and confirm they come back automatically.
- [ ] Override the low-income flag for one student and confirm the aggregate count changes
      accordingly, with no individual free-text note ever appearing in the report.
- [ ] Negative check: open the student-facing anonymized version of the numbers and confirm
      it never shows a name, an individual row, or a way to identify any one student.

## Related

- `requirements-deadline-holds.md`: the one automatic trigger for the exclusion flag.
- `requirements-engine.md`: the active-membership status this report reads.
- `../roles-and-access.md`
