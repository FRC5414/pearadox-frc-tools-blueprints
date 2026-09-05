# Editor roster

**Who uses it:** mentors and admins grant it; students receive it
**Part of:** The Pearadoc
**Builds on:** `../roles-and-access.md`

## Why it exists

Editing should be open to the students actually doing outreach work, not
locked to staff alone, but it should not be automatic for every student
either. A roster page lets staff hand out that ability deliberately, the
same pattern the team uses across its other internal tools.

## What it does

- Lists every student account.
- A single toggle per student grants or removes the editor role for this
  app.
- Staff do not need this toggle; they can already edit everywhere.
- The change takes effect immediately: the next time that student loads a
  page, the Add and Edit buttons appear (or disappear).

## How it flows

1. Staff opens the roster page from within this app.
2. They find a student and switch the toggle on.
3. That student can now add and edit records and can view VIP contacts;
   nothing else about their account changes.
4. If a student stops helping with outreach, staff switches the same
   toggle off and their editing ability disappears immediately.

## Rules and edge cases

- Only staff can reach this page at all; a student, including an existing
  editor, never sees it.
- The toggle only ever applies to student accounts; staff roles are
  handled separately and are not listed here.
- Granting the role does not change anything else about that student's
  account elsewhere in the team's tools.
- There is currently no way for a student to request the role from inside
  the app; that ask still has to reach staff some other way.

## What it needs to remember

Nothing of its own beyond a single yes-or-no flag on each student's
account, kept alongside the rest of that account's roles and permissions.

## What the screen looks like

A simple list of students with one toggle each.

```
+--------------------------------------------------+
| Editor roster                                      |
+--------------------------------------------------+
| Student            Pearadoc editor                |
| Ada Lovelace        [x] on                         |
| Alan Turing         [ ] off                        |
+--------------------------------------------------+
```

## How to check it works

- [ ] As staff, grant the role to a student: that student immediately sees
      Add and Edit buttons elsewhere in the app.
- [ ] Revoke it: the buttons disappear for that student on their next page
      load.
- [ ] As a student who is not staff, confirm this page cannot be opened at
      all (should NOT be possible).

## Related

- `../roles-and-access.md`
- `editing-and-maintenance.md`
- `vip-contacts.md`
