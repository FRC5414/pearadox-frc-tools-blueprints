# Impact Library

**Who uses it:** students, mentors, admins (any signed-in team member browses; editors and staff write)
**Part of:** The Pearadoc
**Builds on:** nothing

## Why it exists

Outreach teams write a lot of one-off documents: thank-you letters, sponsor
one-pagers, camp curriculum, publications for a team award submission (many
FRC teams call their top honor the Impact Award, judged partly on years of
community outreach). Before this existed, those documents lived scattered
across shared drives with no way to tell what was finished, what had gone
stale, or what was just an idea nobody had made yet. The Impact Library is
one catalog of every such document, each with a clear status.

## What it does

- Lists every impact document and template the team has made, each linking
  out to the real file.
- Every document carries exactly one status: evergreen (always current),
  current (finished and dated), needs an update, planned (wanted but not
  made yet), or archived.
- Status chips at the top filter the list to just one status, with a count
  on each chip.
- A document can be flagged as having an accompanying video, with its own
  transcript link.
- Each entry can record who worked on it and a short, human note of when it
  was last refreshed.
- Editors add, edit, and remove documents on the same page everyone browses;
  a plain member only reads.

## How it flows

1. Any signed-in team member opens the Impact Library and sees every
   document, with its status shown as a small colored label.
2. They click a status chip (All, Evergreen, Current, Needs update, Planned,
   Archived) to narrow the list; the chip shows how many documents are in
   that state.
3. Clicking a document's name opens the real file in a new tab.
4. An editor clicks "Edit" to change a document's status, swap its link, or
   fix its description. The change saves immediately.
5. A document stuck at "Planned" or "Needs update" appears on the site's
   needs-attention list until someone changes it.

## Rules and edge cases

- Statuses are exclusive: a document cannot be both "current" and "needs
  update" at once, so the filter chips always add up to the total.
- A document with no link is expected while it is "Planned" (it does not
  exist yet); the needs-attention list is what flags a document that should
  have a link and does not.
- Deleting a document outright is limited to staff, since removing history
  should never be a casual click for anyone still learning the tool.
- Editors can add and edit freely; nothing here requires a second approval
  step, since every change is recorded (see the editing feature) and easy to
  fix again if it is wrong.

## What it needs to remember

For each document: its name, a plain description, a link to the actual
file, one status, whether it has a video and, if so, a transcript link, a
note of who worked on it, and a plain-language note of when it was last
refreshed.

## What the screen looks like

A status chip row up top, then a simple list of cards, one per document.

```
+--------------------------------------------------+
| Impact Library                       [Add document]|
+--------------------------------------------------+
| All(42) Evergreen(20) Current(10) Needs update(5) |
| Planned(4) Archived(3)                             |
+--------------------------------------------------+
| Thank-you letter template      [Evergreen]  [Edit]|
|   By: Outreach team   Last updated: last spring   |
+--------------------------------------------------+
| Sponsor one-pager               [Needs update]    |
+--------------------------------------------------+
```

## How to check it works

- [ ] Open the Impact Library as a plain (non-editor) member: every document
      is visible and every link opens, but there is no Add or Edit button.
- [ ] Click a status chip: only documents in that status remain, and the
      chip's own count matches what is shown.
- [ ] As an editor, change a document's status: the change appears
      immediately and the old status chip's count goes down by one.
- [ ] As a plain member, confirm there is no way to delete a document
      (should NOT be possible).

## Related

- `editing-and-maintenance.md`
- `global-search.md`
- `../roles-and-access.md`
