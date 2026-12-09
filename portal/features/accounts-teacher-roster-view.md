# Teacher roster and student page

**Who uses it:** teachers
**Part of:** Portal
**Builds on:** [accounts-teacher-accounts.md](accounts-teacher-accounts.md)

## Why it exists

A teacher at a competition or a Saturday meeting is asked "is this kid one of
yours, and are they allowed to be here?" They need to look a student up, see
who is traveling, and find a guardian or an allergy note in a hurry. But a
teacher must not see fees, applications, or demographics. This feature gives
a deliberately narrow, read-only view of the same roster staff use.

## What it does

- A roster with three scopes as large tabs: **My school** (the default when
  the teacher has a school), **All schools**, and **Traveling** (a picker of
  open events, defaulting to the next competition).
- Traveling shows each member's days ("all days" or "Saturday only") and a
  medication flag.
- Search by name (never by ID number), a rookie or veteran filter, and sortable
  columns. On a phone each student is one big tappable card.
- A read-only page per student: name, school, class year, shirt size, rookie or
  veteran, the student's own email and phone, guardian names and contact
  details, allergies and dietary needs, a summary of attendance hours, the
  events they are on, and how many requirements they have done.
- No editing, no groups, no previous seasons, no deadline tabs, no preview
  as someone else.

## How it flows

1. The teacher opens the roster and lands on their own school.
2. They switch scope, search, or pick an event to see who is traveling.
3. They open a student to see guardians, allergies, and events.

## Rules and edge cases

- **One short list decides what a teacher may see**, kept in one place. Every
  database read made for a teacher is built from that list, so a column that
  is not named there is never fetched. Hiding something in the screen is not
  the rule; not reading it is.
- **Never shown to a teacher:** application answers and reviews, fee amounts and
  payment details, waivers and notes on them, financial notes and employers,
  demographics, the interest answers from registration, hours submissions and
  proof photos, roster photos, student ID numbers, login details, and
  missed-deadline holds.
- **Requirement progress is done or not, nothing more.** It must still come
  from the one shared rule that decides whether something is complete, but
  that rule normally reads fee amounts because a waived fee counts as done. A
  special mode reads only the keys it needs, and a test runs it beside the
  full version to prove both give the same answer.
- **Only active students of the current season are found.** An old season's
  record, an inactive student, an alumnus, or a made-up id all read as
  "not found". A failed read says "could not be loaded", not a crash.
- **Guardians come from the family profile** of every approved link, with
  duplicates merged by email (a repeat fills in a missing phone).
- **The roster table and its loader are shared with the staff roster**, with
  switches deciding which columns and controls appear, so the two never drift.
- **A test fails the build** if a teacher path reads a table or column outside
  the list, or reads everything with a wildcard.

## What it needs to remember

Nothing new. It reads existing student, family, event, and hours records
through the narrow list above.

## What the screen looks like

```
+--------------------------------------------------+
| [ My school ] [ All schools ] [ Traveling ]       |
| Search name...        Rookie/Veteran   Sort       |
+--------------------------------------------------+
| Name           School   Grad  Hours   Progress    |
| Grace Hopper   School A  2028  64.0    6 of 8     |
+--------------------------------------------------+
| Traveling: [ Event picker v ]   Days     Meds      |
| Grace Hopper                    All days   -       |
+--------------------------------------------------+
```

## How to check it works

- [ ] Sign in as a teacher with a school set and confirm only that school's
      students show under My school.
- [ ] Open a student and confirm guardians and allergies show but no fee,
      application, or demographic information does.
- [ ] Pick an event under Traveling and confirm members from every school show.
- [ ] **Should NOT work:** change the address to an inactive student's page or a
      made-up id; it must say not found.

## Related

- [accounts-teacher-accounts.md](accounts-teacher-accounts.md)
- [requirements-engine.md](requirements-engine.md)
