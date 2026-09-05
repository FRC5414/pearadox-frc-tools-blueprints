# Deadline reminders and countdowns

**Who uses it:** mentors, students
**Part of:** Team Portal
**Builds on:** requirements-engine.md

## Why it exists

Before a big deadline (the first big batch of paperwork and trainings, for example), a
mentor needs to chase down whoever is behind: post a reminder in a group chat, send an
email, or DM specific people. Doing that by hand meant scrolling the progress grid and
copying names one by one. This feature turns "who is behind on this deadline" into ready
to use message drafts in one click, and gives students a plain, visible countdown so they
do not find out about a deadline the day it passes.

## What it does

- A mentor picks a deadline group and sees exactly who still owes work for it, and which
  specific items each of them owes.
- The page shows how each person can be reached (team chat, personal email, a parent's
  email) and flags anyone reachable by none of those, so a mentor knows to reach them another
  way.
- It generates two ready-to-copy group messages, one aimed at students and one aimed at
  parents, each with the recipient list and a subject/body a mentor can paste into email or
  chat.
- It also generates a personalized draft for each individual behind, listing exactly what
  they still owe, so a mentor can send a one-to-one nudge without composing it from scratch.
- Students see a plain-language countdown ("12 days left") on their own dashboard and to-do
  list next to each deadline group, which turns more urgent in appearance as the date gets
  close.
- A short help note explains to a student what the countdown means and what happens if they
  miss it.

## How it flows

1. A mentor picks a deadline group and sees exactly who still owes work for it and what each of them still needs to do.
2. The page also shows how each person can be reached, and flags anyone reachable by none of the usual ways.
3. The mentor copies a ready made group message aimed at students, another aimed at parents, or a personalized draft for one specific person listing only what they owe.
4. The mentor pastes whichever draft they want into their own email or chat tool and sends it themselves; nothing on this screen sends anything on its own.
5. Meanwhile, students see a plain countdown next to each deadline on their own dashboard and to do list, which looks more urgent as the date gets closer.
6. A short help note explains what the countdown means and what happens if a student misses it.
7. Once someone finishes everything a deadline group asks for, they drop out of the "who is behind" list on their own, with no extra step from a mentor.

## Rules and edge cases

- **Nothing here can send a message by itself.** Every action on this tool copies text to
  the clipboard; a person has to paste it into their own email or chat tool and press send.
  This is a deliberate choice so a real person is always the one deciding whether, and how,
  to reach a family, rather than an automated system emailing minors or their parents on its
  own.
- **"Who is behind" always comes from the same completion logic as everyone's own
  checklist**, so the reminder list can never show someone as behind when their own to-do
  page and their mentor's progress grid both already show them done, or vice versa.
- **Everyone active is considered, even someone who never finished basic registration.**
  Someone who has not even completed the team's own sign-up steps is exactly the kind of
  person a reminder should reach, so this tool does not filter them out the way some other
  staff views do.
- **Group messages stay generic on purpose.** They point each reader to their own personal
  checklist rather than trying to list every person's specific missing items inside one mass
  email, which would be both unreadable at scale and easy to get wrong. Personal detail
  belongs only in the one-to-one drafts.
- **A countdown is computed on the reader's own device, from the team's official time zone**,
  never from the server's clock at page-build time, so the number of days left cannot be
  stale by the time someone actually looks at the page.
- **Wording changes by requirement type.** A running-total item shows something like "6 of 15
  hours logged"; a pick-any-few item shows "1 of 3 passed"; a plain item shows just its name.
  A requirement with no way to show partial progress gets no progress note at all, rather
  than a made-up number.

## What it needs to remember

Nothing new: this feature reads the same requirements, completions, and student contact
information the rest of the checklist system already tracks (see `requirements-engine.md`),
and computes its message drafts and countdowns on the fly. It writes nothing back.

## What the screen looks like

```
+----------------------------------------------------------+
| Reminders: Due by Oct 3          12 days left   [Refresh] |
+----------------------------------------------------------+
| Reachable by: 41 chat | 44 email | 2 unreachable          |
+----------------------------------------------------------+
| [Copy student email draft]   [Copy parent email draft]    |
+----------------------------------------------------------+
| A. Lovelace   (1 of 3 passed, hours 6/15)     [Copy draft]  |
| G. Hopper     (Program training not started)  [Copy draft]  |
+----------------------------------------------------------+
```

## How to check it works

- [ ] As a mentor, open the reminders tool for a deadline group and confirm the list of
      "who is behind" matches what the progress grid shows for that same deadline.
- [ ] Confirm a student who has finished everything for that deadline group never appears
      in the behind-list, even if they are behind on a different, later deadline.
- [ ] Copy a personalized draft and confirm it lists only the items that specific student
      still owes, not every requirement on the team.
- [ ] As a student, confirm the countdown next to a deadline that has already passed no
      longer shows a positive number of days.
- [ ] Negative check: nothing on this page should ever send a message on its own. Every
      button should only copy text to the clipboard; leaving the page (or closing the tool)
      should never have delivered anything to a student or parent.

## Related

- `requirements-engine.md`: the completion rules this tool targets.
- `requirements-deadline-holds.md`: what happens to someone still behind after the deadline
  passes.
- `../roles-and-access.md`
