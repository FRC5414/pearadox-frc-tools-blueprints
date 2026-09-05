# Import a sign-up list to an event roster

**Who uses it:** mentors, admins (with the sign-ups permission)
**Part of:** Team Portal
**Builds on:** an event that already has a list of people who signed up for it

## Why it exists

At the start of a season, or before a big event, students sign up through the
team's sign-up feature well before a mentor is ready to build out that event's
official roster. Copying every signed-up name over to the roster by hand was
tedious and error-prone. This feature turns that copy job into one button.

## What it does

- Copies everyone who signed up for an event onto that event's official roster with one click
- Only adds people who are not already on the roster; running it again never creates duplicates
- Lists exactly who it added, sorted by last name, right after it runs
- Reminds the mentor that adding those same people to the team's chat groups is still a separate manual step
- Never removes anyone already on a roster, even someone who later cancels their sign-up
- Skips a record with no usable name on the display list rather than showing a blank line, while still adding that person to the roster
- Can be safely re-run any time more people sign up later

## How it flows

1. Students sign up for an event through the sign-up feature.
2. A mentor with the sign-ups permission opens that event's admin page and presses "Import signed-up roster to event."
3. The system adds every signed-up student who is not already on the roster.
4. The page reports how many were added out of how many signed up, and lists their names underneath.
5. The mentor uses that name list to go add those same people to the team's chat groups by hand.

## Rules and edge cases

- The import can only ever add people, never remove them, even after someone withdraws their sign-up. Removing someone from a roster is a separate, more tightly gated action elsewhere.
- The sign-ups permission alone is enough to run this import. Because it is add-only, it does not need the stricter permission that governs removing people from a roster.
- If looking up someone's name fails after the roster add already succeeded, the import still reports success with a shorter name list rather than reporting a failed import. The roster add is the important part; the name list is a convenience on top of it.
- Names show a person's preferred first name when they have set one, otherwise their legal first name. The list is sorted by last name, which makes it easy to check off against another list by hand.
- The system keeps track of who was added and roughly when, so "who did the most recent import add" can be reconstructed later even without the on-screen list, which matters if the browser tab was closed before anyone wrote the names down.

## What it needs to remember

Which event each sign-up applies to; who is currently on an event's roster and
approximately when they were added, so a later import (or a person looking
back) can tell which names came from which run.

## What the screen looks like

```
+--------------------------------------------------+
| Event: Week 1 Meeting                             |
+--------------------------------------------------+
| [Import signed-up roster to event]                |
+--------------------------------------------------+
| Added 5 of 38 signed-up students to the roster.   |
| Now add these to the team chat:                   |
|  - Ada Lovelace                                    |
|  - Grace Hopper                                    |
|  - Marie Curie                                     |
+--------------------------------------------------+
```

## How to check it works

- [ ] Sign up a few test students for an event, run the import, and confirm they appear on the event roster and their names appear in the added list.
- [ ] Run the import again with no new sign-ups; confirm it reports zero added and adds nobody twice.
- [ ] Manually add someone to the roster before running the import; confirm the import does not duplicate or disturb that person.
- [ ] Cancel a sign-up after that person has already been imported; confirm the import does NOT remove them from the roster (removal is a separate action, not something the import should ever do).

## Related

- staff-reports-hub.md
- staff-slack-sync-digest.md
