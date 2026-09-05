# Student-authored self-assessments

**Who uses it:** students, mentors, admins
**Part of:** Team Portal
**Builds on:** training-self-assessments.md

## Why it exists

Students often know a niche skill (a CAD trick, a scouting technique, a specific tool)
better than the mentors who would otherwise have to author a training assessment about it.
Letting a student build and submit their own self-assessment, for a mentor to review and
publish, turns any student's expertise into training material the whole team can use,
without giving a student the ability to publish untested content straight to the roster.

## What it does

- Any student can create their own self-assessment using a simplified version of the same
  editor staff use, including built-in guidance and a guided first-time walkthrough aimed at
  someone who has never built one before.
- A student's in-progress assessment is private: visible only to its author and to staff who
  review this kind of content, never to other students.
- A student can save an incomplete draft at any time, and try it out themselves in a full
  practice run before deciding it is ready, with nothing recorded from that practice run.
- When ready, the student submits it for review, moving it into a staff review queue.
- A staff reviewer can publish it as-is, edit it and then publish, or leave it for the
  student to keep working on.
- Once published, a student-authored assessment becomes an ordinary published assessment
  like any other and is owned by staff from that point forward; its original student author
  can no longer edit or delete it.
- A student may set a prerequisite on their own draft (to sequence their own content), but
  can never link their own assessment to a membership requirement; only staff can make an
  assessment count toward a student's official checklist.
- A student can only have a limited number of unpublished drafts and submissions open at
  once, to keep the review queue from filling up with abandoned half-finished attempts.

## How it flows

1. A student opens the simplified editor and starts building their own assessment, guided by a walkthrough aimed at someone who has never made one before.
2. They save an incomplete draft at any point, and can try it themselves in a full practice run before deciding it is ready, with nothing recorded from that run.
3. While it is a draft, it is visible only to the student who made it and to staff who review this kind of content, never to any other student.
4. When ready, the student submits it for review, which moves it into a queue staff check.
5. A staff reviewer opens the queue, and either publishes it as it is, edits it first and then publishes, or sends it back for the student to keep working on.
6. Once published, it becomes an ordinary assessment available to every student like any other, and it now belongs to staff: the original student author can no longer edit or delete it.
7. From then on, only staff can link a published assessment, student made or not, to a membership requirement, so a student's own work can never automatically count toward anyone's checklist unless staff decide it should.

## Rules and edge cases

- **A student can only ever read or change their own drafts, and a wrong attempt should look
  exactly like the item does not exist**, never reveal that some other student's private
  draft exists at all.
- **Certain fields are always stripped from anything a student submits, no matter what they
  send**: a link to a membership requirement, an internal review note meant for staff only,
  and a jump straight to published status. A student's own authoring session can only ever
  reach draft or submitted-for-review, never published, on its own.
- **Once something is published, it is staff-owned, not student-owned, permanently.** The
  original author loses edit and delete rights the moment a reviewer publishes it, since it
  is now official training material other students rely on.
- **A cap on how many drafts and submissions a single student can have open at once is a
  deliberate throttle, not a bug**, so one student's abandoned experiments cannot flood the
  staff review queue or slow it down for everyone else.
- **A practice run a student takes of their own draft records nothing and affects nobody's
  completion status.** It exists purely so the author can try their own assessment before
  deciding it is ready for review.
- **Any image a student uploads while authoring should be held to a tighter size limit than
  a staff upload**, since this is an untrusted, high-volume, self-service path rather than a
  small number of trusted staff accounts.
- **Free text in a student-authored assessment must render safely**, treating anything a
  student writes as plain text or safely-formatted text, never as raw code that could run in
  another visitor's browser.

## What it needs to remember

Reuses the same assessment record described in `training-self-assessments.md`, with two
additions: who originally authored it (kept even after it is published and staff-owned), and
when it was submitted for review (used to order the staff review queue, most recently
submitted first).

## What the screen looks like

```
+----------------------------------------------------------+
| My self-assessments                    [+ Create new]     |
+----------------------------------------------------------+
| CAD Fillets 101         Draft            [Edit] [Preview]  |
| Pit Scouting Basics     Awaiting review                     |
+----------------------------------------------------------+

Staff "For Review" queue:
+----------------------------------------------------------+
| Pit Scouting Basics   by A. Lovelace   Submitted   [Review]  |
+----------------------------------------------------------+
```

## How to check it works

- [ ] As a student, create a draft assessment, save it incomplete, and confirm no other
      student can see it.
- [ ] Submit it for review and confirm it now appears in the staff review queue.
- [ ] As staff, publish it and confirm it now behaves exactly like any other published
      assessment for every student.
- [ ] As the original student author, confirm you can no longer edit or delete it once it
      has been published.
- [ ] Negative check: as a student, attempt to link your own draft assessment directly to a
      membership requirement and confirm the system does not allow it under any path,
      including a direct attempt that bypasses the normal editor screen.

## Related

- `training-self-assessments.md`: the underlying assessment engine this reuses.
- `../roles-and-access.md`
