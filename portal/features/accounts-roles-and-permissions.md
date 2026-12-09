# Roles, and permissions granted one person at a time

**Who uses it:** admins (grant), mentors and committee members (hold)
**Part of:** Portal
**Builds on:** [accounts-sign-in.md](accounts-sign-in.md)

## Why it exists

A small team of mentors and volunteers needs very different slices of
access: one mentor reviews applications, another manages travel events,
another needs to see financial notes, and most need none of that. A handful
of fixed roles ("staff can see everything" or "staff can see nothing") is
either too loose around sensitive family information or too restrictive to
be useful day to day. The fix is to keep roles broad (who someone
fundamentally is) but hand out individual abilities to individual people,
so access always matches what one specific person actually needs to do.

## What it does

- Every account has exactly one role: student, parent, teacher, mentor, admin, or
  committee member. A teacher is deliberately NOT a staff role: every "any staff"
  check keeps refusing it, and it holds no individual abilities (see
  [accounts-teacher-accounts.md](accounts-teacher-accounts.md)).
- Admins can do anything, everywhere, with no exceptions and nothing to
  configure.
- Committee members (people who help run logistics and events, not
  necessarily technical mentors) start with nothing granted; every ability
  they have was switched on for them individually.
- Mentors start with a small, sensible default bundle (seeing the roster,
  handling routine verifications) but anything beyond that, such as seeing
  financial notes or managing a specific tool, is an individual switch an
  admin flips for that one mentor.
- These switches are per-person, not a second tier of roles: granting one
  mentor the ability to manage events does not change what any other mentor
  can do.
- Every gated report or data view in the system is tied to exactly one
  named ability, listed in a single catalog, so "who can see the contact
  list" is one line of configuration rather than a decision buried in code.
- A staff member who lacks the ability for a given report simply doesn't see
  that report's card at all, rather than seeing it and hitting an error.

## How it flows

1. An admin opens a staff member's account.
2. They see a list of individual ability switches, grouped and labeled in
   plain language (view contact info, manage events, review applications,
   and so on).
3. The admin turns specific switches on or off for that one person.
4. The next time that mentor loads any page, their access reflects the
   current switches; nothing needs a fresh sign-in.
5. When that mentor opens the reports area, they only see cards for the
   reports whose required ability they hold.

## Rules and edge cases

- Admin status overrides every individual switch; there's no way to
  configure an admin down to less access.
- Committee members deliberately get no defaults, so every ability they
  have was a deliberate choice by an admin, not an assumption based on
  their role.
- A handful of views are intentionally left open to any staff member even
  though changing that same data is gated (for example, any mentor can view
  a shared sign-up sheet, but editing it needs a specific ability). That
  split, open reads for routine shared information, gated writes and gated
  sensitive reads, is a deliberate pattern worth copying rather than an
  oversight.
- A new report should always be wired to exactly one ability from the
  catalog. A report with no ability requirement attached would be visible
  to every mentor by accident.
- One narrow exception exists outside the switch system: a form can name a
  single specific mentor as its reviewer, and that named mentor can act on
  just that one item with no ability grant at all. This is meant for
  one-off, per-item assignments, not as a substitute for a standing ability.
- **Keep one list of roles, and make each gate name the roles it admits.** A role
  added later is then refused everywhere until someone opts it in on purpose,
  which is the safe direction to be wrong in. The same applies to every sibling
  tool: each admits an explicit list of roles.

## What it needs to remember

For every staff account: its role, and the list of individually granted
ability labels it currently holds. For every gated report or view: which
single ability label is required to open it.

## What the screen looks like

A staff directory where each row expands into a set of toggle switches,
grouped by category.

```
+--------------------------------------------------+
| Staff permissions                                  |
+--------------------------------------------------+
| Name              Role       Abilities             |
| A. Mentor         Mentor     [Manage Events] [+3]  |
| B. Committee      Committee  [none granted]        |
| C. Admin          Admin      (all, not editable)   |
+--------------------------------------------------+
| Editing: A. Mentor                                 |
|  [x] View roster        [ ] View financial notes   |
|  [x] View contact info  [x] Manage events          |
|  [ ] Review applications [ ] Manage a specific tool |
+--------------------------------------------------+
```

## How to check it works

- [ ] Grant a mentor a single ability tied to one report: they now see and
      can open exactly that report, and no others they weren't already
      granted.
- [ ] Remove that ability: the report's card disappears for them and the
      page itself refuses to open directly.
- [ ] Confirm a committee member with nothing granted sees none of the
      gated reports.
- [ ] **Should NOT work:** a mentor without an ability for a given report
      should never be able to reach it by typing its address directly, even
      though the card is hidden.

## Related

- [accounts-teacher-accounts.md](accounts-teacher-accounts.md)
- [accounts-student-sub-roles.md](accounts-student-sub-roles.md)
- [accounts-disable-account.md](accounts-disable-account.md)
- [accounts-admin-accounts-page.md](accounts-admin-accounts-page.md)
