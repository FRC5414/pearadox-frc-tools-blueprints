# Deadline-miss holds

**Who uses it:** admins, mentors, students, parents
**Part of:** Team Portal
**Builds on:** requirements-engine.md

## Why it exists

When a deadline passes with a student still owing required work, the team needs a real
consequence, not sign-ups and event participation until they catch up, without erasing the
student from the roster or their login. Before this existed, the choice was all or nothing:
either do nothing, or mark someone fully "inactive" and lose them from every staff list,
which made it impossible for a mentor to even find and help them. This feature adds a
middle state: a student can be placed on hold for missing a deadline, which narrows what
they can do without hiding them from anyone who needs to see them.

## What it does

- A mentor with admin rights picks a deadline group whose due date has passed and previews
  exactly who missed something and what, before anything happens.
- The mentor can deselect anyone from that list (a known exception, a student who emailed
  ahead) before confirming.
- Confirming places a hold on the remaining students: each one keeps their login and can
  still do anything that helps them catch up (take trainings, submit forms, log hours,
  update their profile), but loses the ability to use up limited resources: signing up for
  an event, responding to a meal count, registering or paying for an event, or requesting a
  chat invite.
- A held student sees a clear banner on their dashboard explaining exactly what they missed
  and by when, with a way to ask for a review if they think it is a mistake. A linked
  parent sees the same explanation.
- The exact reason recorded at the moment of the hold never silently changes later, even if
  the underlying requirement is later renamed or re-dated.
- An admin can clear a hold for a student at any time; nothing clears itself automatically.
- Every sibling tool the student can otherwise reach (a parts-tracking tool, a fundraising
  tool, an outreach log, a media library, and so on) automatically blocks that student's
  session the moment they are on hold, and automatically lets them back in the moment the
  hold clears, with no extra step in any of those tools.
- Confirming a hold produces a short task list for the mentor of everything that has to
  happen OUTSIDE the portal (deactivating a chat account, freeing an event sign-up slot for
  someone else), since none of that is automated.
- A physical sign-in kiosk on-site shows a distinct visual signal for a student who is on
  hold, separate from any "still owes something" indicator, so an adult on duty can quietly
  pull the student aside without announcing it to the room.
- A held student is excluded from grant/report head counts automatically while on hold, and
  automatically included again once cleared.

## How it flows

1. A due date passes with some requirements in a deadline group still unfinished for some
   students.
2. An admin opens the hold tool, picks that deadline group, and previews the list: every
   student who missed something, and exactly what.
3. The admin deselects anyone who should be spared, then confirms.
4. The system re-checks the list at the moment of confirming (in case someone finished in
   the meantime) and only holds whoever is still actually behind.
5. Each held student's dashboard shows the hold banner; a linked parent's dashboard shows
   the parent-facing version; every sibling tool starts blocking that student's session.
6. The admin works through the generated task list for anything outside the portal.
7. Later, an admin reviews the held list (which shows a "now caught up" note for anyone who
   has since finished) and clears holds one at a time or in a batch.

## Rules and edge cases

- **A hold is a separate flag from a student's overall membership status.** The student
  stays a normal, visible, active member on every staff list; only a small set of
  participation actions are blocked. This matters because reusing the general "not an active
  member" status would have hidden held students from the very staff lists a mentor needs to
  find and help them.
- **Vocabulary matters: "missed deadlines" and "inactive" are two different things and must
  never be used interchangeably.** "Missed deadlines" describes this hold, a temporary,
  reversible, deadline-driven state. "Inactive" describes someone who has actually left the
  team. Mixing the words up reads to a parent as far more serious than it is, and a student
  who is genuinely no longer on the team should never be described with hold language.
- **The reason is frozen at the moment of the hold, not recomputed later.** If a requirement
  is renamed or its due date is changed afterward, the explanation a held student and their
  parent see must keep saying what was actually true when they were held, not silently
  rewrite history.
- **Between previewing and confirming, someone can finish their last item.** The confirm
  step must re-check live and quietly drop anyone who caught up in that window, rather than
  holding them anyway because they were on the earlier preview list.
- **Clearing a hold restores participation immediately, but never automatically.** No
  automatic process re-checks and un-holds someone just because they finished the missed
  work late; an adult decides when to clear it, since "no longer eligible for this season's
  participation" is a policy call, not a computation. A student who catches up shows a
  visible "now caught up" note to make that decision easy, though.
- **Clearing a hold can accidentally undo an unrelated exclusion.** If a student had been
  excluded from head counts for a completely different reason before being held, clearing
  the hold can reset that exclusion back to "included" as a side effect. Whoever clears a
  hold should double check that flag rather than assume it is untouched.
- **What is blocked follows one rule: never let a held student consume a limited resource,
  but never block anything that helps them catch up.** Signing up for a capped event slot,
  responding to a meal count, and registering for a paid event all consume something scarce
  and are blocked. Logging in, taking trainings, submitting the items they are behind on, and
  updating their own profile all help them catch up and stay open. Leaving a sign-up they
  already claimed is also always allowed, since that frees the slot for someone else.
- **Nothing here ever sends an automatic message to a student or a parent.** The dashboard
  banner is the only automatic notice, because the team's standing rule is that a real person
  decides when and how to reach a family; this feature never emails or messages on its own.
- **The consequence must be visible somewhere adults actually stand, not buried in a menu.**
  A sign-in kiosk indicator was added specifically because a dashboard banner alone is easy
  for a student to not read; an in-person, quiet cue at the point of sign-in reaches the
  student even if they never open the portal at home.
- **Sibling tools trust one shared standing check, not a copy of the hold logic.** Every
  other tool the team runs off the same shared account system checks the same underlying
  "is this student in good standing right now" fact before letting a student session in;
  none of them re-implement the hold rules themselves. That single check is also what makes
  the block reverse itself automatically the instant a hold clears.

## What it needs to remember

For each held student: when the hold was placed, who placed it, which deadline group it was
for, the due date that was missed, and the specific list of items that were still
incomplete at that moment. Clearing a hold removes this record; it is not kept as a history
log once cleared.

## What the screen looks like

```
+------------------------------------------------------------+
| Deadline hold: Due by Oct 3                                |
+------------------------------------------------------------+
| Preview: 12 students missed something.       [Confirm hold]|
| [x] A. Lovelace   - Program training, Volunteer hours        |
| [ ] G. Hopper     - Handbook self-assessment (deselected)    |
+------------------------------------------------------------+

Dashboard banner (student view):
+------------------------------------------------------------+
| You missed the Oct 3 deadline.                              |
| Not completed: Program training, Volunteer hours.            |
| You can still log in, train, and attend meetings. Sign-ups   |
| and event registration are closed for you right now.         |
| Think this is a mistake? Email the team.                     |
+------------------------------------------------------------+
```

## How to check it works

- [ ] Preview a deadline group and confirm the list matches exactly who the progress grid
      shows as incomplete for that same deadline.
- [ ] Deselect a student before confirming and verify they are not held.
- [ ] Confirm a held student can still log in, take a training, and submit a form.
- [ ] Confirm a held student cannot sign up for a capped event slot or register for a paid
      event, and sees a plain explanation rather than a confusing error.
- [ ] Confirm a linked parent sees the hold explanation for their student.
- [ ] Clear a held student's hold and confirm their sign-up and registration actions work
      again immediately, with no separate step in any other team tool.
- [ ] Negative check: confirm a student who is NOT held is never shown the hold banner and
      is never blocked from any of the actions above.

## Related

- `requirements-engine.md`: the completion rules that decide who missed something.
- `requirements-deadline-reminders.md`: the earlier, softer nudge before a hold is ever
  considered.
- `../roles-and-access.md`, `../data-model.md`
