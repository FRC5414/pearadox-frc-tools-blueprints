# Banquet registration

**Who uses it:** students, parents, mentors and staff
**Part of:** Team Portal
**Builds on:** [events-payments.md](events-payments.md)

## Why it exists

An end-of-season banquet is its own kind of event: instead of a travel
checklist, families need to pick meals, say who is attending, and pay a
ticket price, often for several siblings at once. Reusing the travel-event
machinery for this would drag in a permission-form checklist and hotel rooming
that make no sense for a dinner. This feature reuses the general idea of "an
event with a roster" but swaps in a registration form built for a banquet.

## What it does

- A mentor sets up the banquet's ticket price, informational text, meal
  choices, and any extra per-student questions (like a dietary preference).
- A family with more than one student on the team fills out one registration
  that covers every sibling, instead of a separate form per child.
- Each traveler picks a meal option and answers any extra questions.
- The form shows the amount owed and the same shared payment options used
  elsewhere in the portal.
- A family self-reports that they paid; a staff member confirms it (with an
  optional note).
- Staff mentors and other adult volunteers register separately from families,
  since they are not part of a student's household.
- A mentor can view the full list of registrations, totals, and payment status
  from an admin screen.

## How it flows

1. A mentor sets up the banquet event: price, informational text, and meal
   choices.
2. A parent (or an eligible student) opens the registration form. If they have
   more than one student on the team, the form already knows and shows all of
   them together.
3. They pick a meal for each attending student and answer any extra questions.
4. They see the total owed and pay using one of the shared payment methods.
5. They mark it paid; a staff member later confirms the payment in the admin
   view.
6. A separate staff registration flow lets mentors and volunteer adults sign
   up for their own seat and optionally leave an appreciation gift.

## Rules and edge cases

- **One registration per family, not per student.** Siblings on the team share
  a linked parent account, and the system automatically groups them so a
  parent fills out one form instead of juggling several. Which student
  "owns" the shared registration is picked automatically and is not something
  a family needs to think about.
- **Staff and volunteer adults register on a completely separate track**,
  keyed to their own account rather than to a student, since they are not part
  of a student household.
- **The registration total updates live** as meal choices and attendee counts
  change, so the family always sees an accurate number before paying.
- If the same banquet registration is open in two browser tabs at once (for
  example, a parent on their phone and their laptop), a change in one tab
  updates the other automatically.
- **The optional mentor appreciation gift has no self-report button**, since a
  voluntary gift has no fixed status to confirm the way a ticket payment does.

## What it needs to remember

For the banquet event overall: the ticket price, informational text, the list
of meal choices, and any extra questions to ask each attendee. For each family
or staff registration: which students (or which staff member) are attending,
each attendee's meal choice and question answers, whether payment was
self-reported, and whether staff confirmed it (with an optional note).

## What the screen looks like

```
+--------------------------------------------------+
| End of Season Banquet              May 15         |
+--------------------------------------------------+
| Student 1: [meal choice v]  Allergy note: ____     |
| Student 2: [meal choice v]  Allergy note: ____     |
+--------------------------------------------------+
| Total: $60 (2 tickets x $30)                       |
| [ Pay with app ]  More ways to pay v               |
| [ I've paid ]                                      |
+--------------------------------------------------+
```

## How to check it works

- [ ] Register two siblings on one family form and confirm only one
      registration is created, covering both students.
- [ ] Change a meal choice and confirm the total updates without reloading.
- [ ] Self-report payment as a family, then confirm it shows "confirmed" only
      after staff take that action.
- [ ] As a staff member, register separately from any student and confirm the
      family registration list and the staff registration list stay distinct.

## Related

- [events-payments.md](events-payments.md)
- [events-roster-and-lodging.md](events-roster-and-lodging.md)
