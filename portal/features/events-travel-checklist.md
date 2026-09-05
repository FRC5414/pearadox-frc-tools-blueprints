# Travel requirements checklist

**Who uses it:** students and parents (complete it), mentors (verify it)
**Part of:** Team Portal
**Builds on:** [events-roster-and-lodging.md](events-roster-and-lodging.md),
[events-payments.md](events-payments.md)

## Why it exists

Before a student travels to a competition, a few things have to happen: a
signed permission form, a paid travel fee, and (if the event has meals
provided) answering the food poll. Tracking this by hand for dozens of
students across several events is where paperwork used to fall through the
cracks. This feature gives every traveling student a simple checklist and
gives mentors one place to see who still needs something.

## What it does

- Every student added to a travel event gets a checklist with up to three
  items: a signed permission form, the travel fee, and the food poll for that
  event (if one exists).
- The checklist shows on the student's own dashboard and on the parent's
  dashboard for their linked student.
- A mentor sees the same checklist for every student on the event roster, with
  a clear indicator for anything still outstanding.
- The permission form must be filled out by a parent or guardian, not the
  student. See [Rules and edge cases](#rules-and-edge-cases) for why.
- A student can self-report that they paid the travel fee; a mentor with the
  right permission confirms it (or reverses a mistaken confirmation).
- The food poll item completes itself automatically once the student has
  answered every food poll question for that event, and un-completes itself if
  they later remove an answer.
- A mentor can print a set of the signed permission forms, grouped by school,
  for handing to school administrators.

## How it flows

1. A mentor adds a student to a travel event's roster (see
   [events-roster-and-lodging.md](events-roster-and-lodging.md)).
2. The student's dashboard and their parent's dashboard both show the new
   checklist.
3. A parent signs in to their own account and fills out the permission form
   for their student. The student's dashboard tells them to have a parent do
   this rather than offering a "fill this out" button itself.
4. The student (or a parent) marks the travel fee as paid using one of the
   accepted payment methods (see [events-payments.md](events-payments.md)).
   A mentor confirms the payment came through.
5. The student answers the food poll for the event, if there is one; the
   checklist item completes on its own.
6. A mentor reviews the roster at a glance and follows up with anyone who has
   an item still outstanding, especially close to the trip.

## Rules and edge cases

- **The permission form is a parent's job, not the student's.** It requires a
  guardian's signature, and giving the student a direct "fill this out" button
  made it too easy for a student to complete it themselves. The student-facing
  page tells them to have a parent sign in and do it from the parent's own
  account, and even names which login the parent should use so a parent unsure
  of their account does not accidentally register a second, duplicate one.
- **A family with more than one traveling student picks which one they are
  filling the form out for.** The system double-checks that the chosen
  student is really linked to that parent and really on that event's roster,
  so one family member cannot accidentally fill out or view another family's
  form.
- **A student whose family has fallen behind on membership requirements can be
  blocked from submitting the permission form**, because travel spends a
  limited team resource (seats, hotel rooms, meals) that should go to
  students in good standing.
- **A self-reported payment shows as "pending confirmation," not "paid,"**
  until a mentor confirms it. This protects against a student marking
  something paid that never actually arrived.
- Removing a food-poll answer un-completes that checklist item automatically,
  so the checklist always reflects the current state, not a one-time snapshot.
- The old paper permission form is still listed as a reference download for
  anyone who wants to see the original wording, but it is not treated as a
  second way to complete the checklist item.

## What it needs to remember

For each traveling student on an event: whether their permission form is
filled out (and by whom), whether their fee is paid (self-reported, confirmed,
or not started), and whether they have completed the event's food poll. The
permission form itself remembers a set of question-and-answer pairs the
district requires, plus which school the student attends at the time of
signing (so a later school change does not move an already-signed form under a
different school for record-keeping).

## What the screen looks like

The student dashboard shows one checklist card per travel event.

```
+--------------------------------------------------+
| Regional Competition               March 12-14    |
+--------------------------------------------------+
| [x] Permission form (ask a parent to sign in)      |
| [ ] Travel fee: $45          [I've paid] [Pay via]|
| [x] Food poll answered                             |
+--------------------------------------------------+
```

## How to check it works

- [ ] As a student, confirm there is no button that lets you fill out the
      permission form yourself, only guidance to ask a parent.
- [ ] As a parent, fill out the permission form for a linked student and
      confirm the checklist item flips to complete on both the parent and
      student dashboard.
- [ ] Self-report a fee payment as a student and confirm it shows "pending"
      until a mentor confirms it.
- [ ] Answer, then remove, a food poll response and confirm the checklist item
      completes and then un-completes.
- [ ] As a student on a family membership hold, confirm the permission form
      cannot be submitted.

## Related

- [events-roster-and-lodging.md](events-roster-and-lodging.md)
- [events-payments.md](events-payments.md)
- [events-food-polls.md](events-food-polls.md)
- [../data-model.md](../data-model.md)
