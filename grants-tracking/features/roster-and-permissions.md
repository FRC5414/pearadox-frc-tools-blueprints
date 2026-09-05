# Roster and member access

**Who uses it:** mentors and admins with management access (this page itself is not
visible to plain students or to students who only have write access)
**Part of:** Grants Tracker
**Builds on:** nothing (writes one small permission onto the team's shared roster)

## Why it exists

Staff can always add and edit funders, applications, and answers in this tool, but
in practice students do most of that day-to-day work. Rather than making every
contributing student a full staff account, the tool has one narrow "member"
permission a mentor can grant to a specific student, unlocking exactly the writing
ability this tool needs and nothing more. This page is where that permission is
granted and removed.

## What it does

- Lists every student on the team's roster, with a search box.
- Shows a toggle per student for the one available permission this tool grants:
  "Grants member" (the ability to add funders, create and edit applications, and
  write questions and answers).
- Hides students who have missed a required team deadline elsewhere in the team's
  systems by default, since granting a permission to someone who cannot currently
  use the tool anyway is just noise, with a filter to show them if needed and a
  visible count of how many are hidden.
- Marks a hidden or restricted student's status right in the list, so nothing looks
  like it silently disappeared.
- Applies a toggle immediately: no separate "save" step.

## How it flows

1. Someone with management access opens the roster page from the tool's navigation.
2. The page lists students, each showing whether "Grants member" is currently on
   or off for them.
3. Clicking the toggle for a student grants or removes that one permission right
   away, with the button briefly showing a "working" state while it saves.
4. A search box and a deadline-status filter narrow the list; by default, students
   who are not currently in good standing with the team are hidden, with a note
   showing how many are hidden and a way to reveal them anyway.
5. What happens next: the change takes effect immediately and everywhere in the
   tool. The next time that student loads any page here, they can create funders,
   applications, and questions and answers, exactly as if they were staff, with no
   sign-out or delay required.

## Rules and edge cases

- This page only ever grants or removes the ONE narrow "member" permission. It
  cannot make a student a mentor or admin, and it has no effect on any of this
  team's other tools.
- Granting this permission does nothing for a student who is not currently in good
  standing with the team (for example, someone who missed a required deadline);
  their access to the whole tool stays blocked until that is resolved on its own,
  regardless of what this page shows.
- Only management-access staff can reach this page at all; a student granted the
  member permission can use everything it unlocks, but cannot grant that same
  permission to anyone else, and does not see this roster page in the navigation.
- The hidden-by-default students are not permission-restricted here, they simply
  are not currently able to use the tool for an unrelated reason; hiding them is
  purely to keep the day-to-day granting list short and relevant.
- Removing the permission from a student who was mid-way through editing something
  does not undo or roll back anything they already saved; it only affects what they
  can do going forward.

## What it needs to remember

Nothing beyond the one permission label itself, stored on each person's shared team
account (the same account record every one of the team's tools reads from), plus
that person's name for display and search. No grants-specific profile or history
lives here; everything a student did with this permission lives on the applications
and questions themselves, credited to them by the ordinary "who did this" record on
every change (see `application-detail.md`).

## What the screen looks like

A simple filterable list of names with one toggle button each.

```
+--------------------------------------------------+
| Grants Roster                                      |
| Grants member: can add funders, create/edit        |
| applications and Q&A, and claim assignments.        |
+--------------------------------------------------+
| Filter: [Met deadlines v]   Showing 40, 6 hidden    |
| Search students...                                  |
+--------------------------------------------------+
| Ada Lovelace                        [ Grants member]|
| Grace Hopper                        [ Grants member]|
| Katherine Johnson (missed deadline) [ Grants member]|
+--------------------------------------------------+
```

## How to check it works

- [ ] Turning on "Grants member" for a student, then signing in as that student,
      immediately shows write controls (New application, Add question, and so on)
      that were not visible before.
- [ ] Turning the same permission back off removes those same controls the next
      time that student loads a page.
- [ ] A student who missed a required deadline is hidden from the roster list by
      default, with a visible "N hidden" count, and appears when the filter is
      switched to show everyone.
- [ ] A plain student (without management access) cannot open this roster page at
      all, even by guessing its address.
- [ ] A student granted "Grants member" still cannot open this roster page
      themselves; only management access unlocks it.

## Related

- `roles-and-access.md`: the full picture of who can do what across the tool.
- `application-pipeline.md`, `funders-directory.md`, `answer-bank-search.md`: what
  the member permission unlocks.
