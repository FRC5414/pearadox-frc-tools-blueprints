# Editing records and keeping them fresh

**Who uses it:** mentors, admins, and students granted the editor role
**Part of:** The Pearadoc
**Builds on:** `../roles-and-access.md`; touches every browsing section (Impact Library, Events, Teams Assisted, Robot Museum, VIP Contacts)

## Why it exists

The spreadsheet this replaced begged in bold red text for people to keep it
updated, and it still went stale, because nobody could tell what was
missing or who had touched what. Editing needed to be easy enough that a
student does it without help, safe enough that a mistake is never
permanent, and visible enough that "is this current" has an obvious
answer.

## What it does

- Every record type (documents, events, teams, assists, robots, contacts)
  can be added, edited, or deleted right on its own page, through the same
  simple pop-up form.
- Every field in that form only offers valid choices; a status dropdown
  only lists real statuses, so there is no way to save a typo by accident.
- Every add, edit, or delete writes to a permanent history: who made the
  change, what kind of record it touched, and a short label of what
  changed.
- A record can show "last updated by," and a site-wide recent-activity feed
  lists the last several changes anyone made.
- A "needs attention" list surfaces specific, incomplete-feeling records
  automatically: documents stuck as planned or stale, events with no
  retrospective, robots with no photo, and more.
- Deleting something outright (not just editing it) is reserved for staff,
  since it is the one action that cannot easily be undone.

## How it flows

1. An editor opens any list page and clicks "Edit" (or "Add") on a record;
   a pop-up form opens showing only that record's fields.
2. They change a field and save. The form checks every field before the
   save goes through, and points to exactly which field is wrong if
   something does not fit.
3. The save happens immediately, the list refreshes, and the change writes
   to the permanent history behind the scenes.
4. Later, anyone can see that record was "last updated by" that editor, and
   the site-wide recent-activity feed shows the change to everyone.
5. If the record is now missing something important, it appears on the
   needs-attention list until someone fixes it.

## Rules and edge cases

- A plain member never sees an Add or Edit button anywhere; the buttons are
  not just hidden by styling, the server refuses the request too.
- Staff can always edit and delete everywhere with no separate grant
  needed; the editor role exists specifically so trusted students can do
  the same without full staff access.
- Trying to add a record that would duplicate one that already exists fails
  on purpose, with a message pointing to the existing record instead of a
  generic error.
- Writing to the edit history is never allowed to block the edit itself: if
  the history write somehow fails, the edit still saves, and only the
  failure is logged for staff to notice later.
- What counts as "needs attention" is a fixed, specific rule per record
  type (a document stuck at "planned," an event missing a retrospective, a
  robot missing a photo), never a vague staleness score nobody could act
  on.

## What it needs to remember

For the edit history: which record was touched, what kind of record it
was, who touched it, whether it was a create, an update, or a delete, a
short label of what changed, and when it happened.

## What the screen looks like

A pop-up form over the page it was opened from, showing only that record's
fields.

```
+--------------------------------------------------+
| Winter Parade                      [Edit] [x]    |
+--------------------------------------------------+
| Event name     [Winter Parade                 ]  |
| Start date     [year-12-05]                       |
| General cat.   [Parade v]                         |
| What went well [___________________________]     |
|                             [Delete] [Cancel][Save]|
+--------------------------------------------------+
```

## How to check it works

- [ ] As an editor, edit a record's status: it saves immediately and the
      page reflects the new value right away.
- [ ] As an editor, leave a required field blank and try to save: the form
      points to that exact field instead of a generic error.
- [ ] Check that the recent-activity feed shows the edit just made, in
      plain language.
- [ ] As a plain member, confirm the Edit and Add buttons are not present
      anywhere (should NOT be possible to edit).
- [ ] As an editor who is not staff, confirm there is no Delete button;
      only staff see it.

## Related

- `../roles-and-access.md`
- `history-dashboard.md`
- `impact-library.md`, `outreach-events.md`, `teams-assisted.md`,
  `robot-museum.md`, `vip-contacts.md`
