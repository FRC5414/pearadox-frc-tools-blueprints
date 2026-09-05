# Team demographics

**Who uses it:** students, mentors, admins (anyone signed in except parents)
**Part of:** Grants Tracker
**Builds on:** nothing (reads from the team's shared roster, kept elsewhere)

## Why it exists

Many grant applications ask how many students of each gender, race, or economic
background are on the team. That information already exists because students (and
their families) provide it once, during the team's own registration process, for
membership purposes. Rather than making every grant writer track down a mentor for
the current numbers (and rather than ever showing a grant writer any individual
student's personal answers), this page turns that existing data into a small set of
anonymous totals anyone can quote directly in a draft.

## What it does

- Shows the total number of students counted for the current season.
- Breaks that total down by gender and by race/ethnicity, each shown as a count
  and a percentage.
- Shows a single economically-disadvantaged count and percentage.
- Shows every standard category even when its count is zero, plus a "not
  specified" bucket for students who left a field blank, so the breakdown always
  adds up to the total.
- Never shows a name, a list of individual students, or any field beyond these
  aggregate numbers.
- Is readable by any signed-in team member (not just staff), specifically so a
  student drafting a grant application can look the numbers up themselves.

## How it flows

1. Anyone signed in (other than a parent) opens the Demographics page.
2. The page shows the current season's total, a gender breakdown, a race/ethnicity
   breakdown, and an economically-disadvantaged count, each as a simple list of
   labels with counts and percentages.
3. There is nothing to click, filter, or edit here; it is a read-only summary meant
   to be copied straight into a grant application's answer.
4. What happens next: nothing changes as a result of viewing this page. The numbers
   themselves update automatically whenever the underlying registration data or a
   mentor's inclusion decision (see below) changes.

## Rules and edge cases

- Only students marked "active" for the current season, AND not specifically
  excluded by a mentor, are counted. A mentor can exclude an otherwise-active
  student from these numbers by hand (for example, someone who registered but is
  very unlikely to complete the season), which keeps the grant numbers accurate
  without changing anything else about that student's standing on the team.
  Excluding someone here has no other effect anywhere else in the team's systems.
- The economically-disadvantaged count uses whatever a family reported during
  registration by default, but a mentor can override that count for an individual
  student by hand (for example, when a family described financial hardship in free
  text without checking the specific box). That override is deliberately not
  visible anywhere a student could see it; it only ever changes this one aggregate
  number.
- A student who left a demographic question blank at registration is counted under
  "not specified," not silently dropped from the total.
- This page can never show more detail than these few aggregate counts. If a
  future report needs more (names, per-student breakdowns, additional categories),
  that has to live somewhere access-restricted to staff, never here.
- If the underlying data cannot be loaded (a temporary problem, or the tool just
  being set up for the first time), the page says so plainly rather than showing
  numbers that might be wrong.

## What it needs to remember

Nothing of its own. Every number here is computed live, each time the page loads,
from the team's existing roster data (which season is current, each counted
student's reported gender and race/ethnicity, and whether a family reported
qualifying for a reduced-cost meal program or a mentor overrode that call). This
page reads that information; it never collects or stores any of it itself.

## What the screen looks like

A single read-only page: one big total, two side-by-side breakdown cards, and one
economic-status card.

```
+--------------------------------------------------+
| Team demographics                                  |
| Use these numbers when a grant application asks... |
+--------------------------------------------------+
| Students counted (2027 season)                     |
| 62                                                  |
+--------------------------------------------------+
| Gender                  | Race and ethnicity        |
| Male       38  (61%)    | White          30  (48%)  |
| Female     24  (39%)    | Asian          12  (19%)  |
|                         | ... (every option shown)   |
+--------------------------------------------------+
| Economic status                                     |
| 14 students (23%) are economically disadvantaged    |
+--------------------------------------------------+
```

## How to check it works

- [ ] The total on this page matches the number of students an admin can see
      marked active for the current season, minus anyone specifically excluded.
- [ ] Every standard gender and race/ethnicity option appears in its breakdown card
      even if its count is zero, rather than being left out.
- [ ] A student with no answer on file for a demographic field is counted under
      "not specified," and the breakdown's numbers still add up to the total shown
      at the top.
- [ ] No individual student's name, ID, or any field beyond these aggregate counts
      appears anywhere on this page, no matter who is viewing it.
- [ ] A parent account cannot reach this page at all (the whole tool is blocked for
      parents).

## Related

- `roles-and-access.md`: who can view this page.
- `how-we-built-it.md`: what this tool depends on from the team's shared roster.
