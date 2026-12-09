# TIGERs and mentoring hours submissions

**Who uses it:** students (submit), mentors (review)
**Part of:** Team Portal
**Builds on:** [hours-event-registry.md](hours-event-registry.md) (optional
grouping)

## Why it exists

This team tracks two kinds of volunteer participation outside of regular
meetings: "TIGERs" hours (this team's own name for outreach and community
work like parades, demos, and helping run events) and mentoring hours (time
spent directly helping another, usually younger, robotics team). Before this
feature, students logged both kinds through an outside form, a mentor reviewed
them in a spreadsheet by hand, and the two systems never talked to each other.
This feature moves the whole loop into the portal: students submit, a proof
photo backs up mentoring claims, and a mentor reviews and approves from a
queue instead of a spreadsheet.

## What it does

- A student fills out a form to log a TIGERs event: what the event was, when
  and where it happened, what category it falls into, why it mattered, and
  what they personally did.
- A student fills out a separate form to log mentoring hours: the event, the
  date, how many hours, what they did, and either a mentor from the team's own
  staff or an outside adult's name as the person who can vouch for it.
- Every mentoring submission requires a photo of a signed paper form as proof,
  even when a team mentor is named as the verifier.
- A submission can cover more than one day in a row (a multi-day camp, for
  example), with hours entered separately for each day since they can differ.
- A mentor reviews pending submissions in a queue: approve, or reject with a
  reason the student can see. A named verifier (the specific mentor a student
  said could vouch for them) can also review just their own submissions from
  a separate, simpler queue, without needing full review permission.
- A mentor can approve many submissions at once, useful right after a large
  batch of old records is brought into the system.
- A rejected submission shows its reason to the student; the student can
  dismiss the notice once they have seen it, but the submission's status stays
  rejected either way.
- Whether a submission counts toward the CURRENT year's requirement, or is
  kept only as a permanent record, is decided by the date the event actually
  happened, not by when the student got around to submitting it.
- Hours automatically logged by the check-in kiosk at a recognized mentoring
  or outreach activity also land in this same review queue, without a photo
  or a named verifier, since a mentor already ran that activity in person.

Review has a compact table view (name, event date, event, hours, logged start and end, counts, approve, reject, details) with sorting, remembered per person, for batches such as a whole meeting's mentoring hours. The table owns no review behavior: every action opens the same card, so nothing is re-implemented. A paper log with a way to reach the hours page is also available to print for mentors.

## How it flows

1. A student opens the hours page and picks TIGERs or mentoring.
2. They fill in the event details. For mentoring, they name a verifier and
   attach a proof photo.
3. The submission starts in a pending state.
4. A mentor with review permission (or, for mentoring hours, the specific
   named verifier) sees it in their queue, checks the details and any proof
   photo, and approves or rejects it with a reason.
5. The student sees the result. An approved submission counts toward their
   running totals (see [attendance-hours-classifier.md](attendance-hours-classifier.md)
   for how the pieces relate); a rejected one shows its reason until
   dismissed.

## Rules and edge cases

- **Whether a submission counts toward this year is based on the event's real
  date, not the date it was submitted.** Students often log things weeks or
  months late. An old event submitted late does not suddenly count for the
  current year, and a recent event submitted late still does.
- **An old event can still be approved "for the record" without inflating the
  current year's total.** The review queue shows a clear marker for this so a
  mentor approving a batch of older, historical submissions understands they
  are preserving history, not crediting anything new.
- **A mentoring submission always needs a proof photo of a signed form**, even
  when the named verifier is one of the team's own mentors. It just needs to
  clearly show a signature.
- **A student names either a team mentor or types an outside adult's name as
  their verifier, never both at once.** This decides who (if anyone) gets a
  simplified review queue for that specific submission.
- **A multi-day submission requires hours entered for every day it covers,**
  and the total shown to a reviewer is the sum, with the day-by-day breakdown
  available for them to check.
- **A student can ask to correct kiosk-logged mentoring hours.** On a pending mentoring row they propose a start and end plus a reason; the portal computes the hours from the times, and the reviewer sees logged versus requested and can use the request, approve as it stands or reject. Once a reviewer used the request, the student can no longer edit or withdraw it. Sending kiosk hours again never overwrites a request.
- **A review only affects a submission that is still pending.** Two mentors
  reviewing the same submission at the same moment cannot both succeed; the
  second one is told the submission was already handled.
- **A rejected submission's reason is written for the student to read
  directly**, in plain language, not shorthand meant only for other mentors.
- **Hours logged automatically by the check-in kiosk at a recognized activity
  never need a proof photo or a named verifier**, since a mentor already
  supervised that activity in person; a reviewer can adjust the computed hours
  before approving, but cannot edit hours a student typed by hand (they
  reject those with a reason instead). Kiosk-logged mentoring covers time at
  the team's own workspace; the form covers mentoring done elsewhere, so the
  two never overlap by design.

## What it needs to remember

For each submission: which kind it is (TIGERs or mentoring), the event name
(exactly as typed, kept forever even after later grouping it under a shared
event, see [hours-event-registry.md](hours-event-registry.md)), when it
happened, hours claimed (with a day-by-day breakdown for multi-day entries),
a short explanation of impact and personal contribution, a named verifier (a
team mentor or an outside adult's name), a proof photo for mentoring
submissions, its review status, a rejection reason when applicable, who
reviewed it and when, and whether the student has dismissed a rejection
notice.

## What the screen looks like

Student form (mentoring shown; TIGERs is similar without the verifier/proof),
and the mentor review queue:

```
+--------------------------------------------------+
| Log Mentoring Hours                                |
+--------------------------------------------------+
| Event: ______________        Date: __________     |
| Hours: [ 3.0 ]   What did you do: ______________  |
| Verifier: (o) Team mentor [dropdown]                |
|           ( ) Outside adult: __________            |
| Proof photo: [ Upload ]              [ Submit ]     |
+--------------------------------------------------+

+--------------------------------------------------+
| Hours Review    [TIGERs] [Mentoring]  [Select all] |
+--------------------------------------------------+
| Student Name  Event  Event date  Counts for: 2026-27|
|   [View proof]         [Approve]  [Reject v]        |
+--------------------------------------------------+
|                              [ Approve selected ]   |
+--------------------------------------------------+
```

## How to check it works

- [ ] Submit a mentoring entry naming a team mentor as verifier and confirm it
      appears in that mentor's own simplified queue.
- [ ] Submit a mentoring entry with no proof photo attached and confirm the
      submission is rejected by the form itself before it can be sent.
- [ ] Submit an event dated before the current counting period and confirm
      the queue shows it as "record only, will not count this year," and that
      approving it does not change the student's current-year total.
- [ ] Reject a submission with a reason, confirm the student sees the exact
      reason, dismiss it, and confirm the submission stays rejected.
- [ ] As a student, confirm you cannot see or act on anyone else's pending
      submissions, only your own.

## Related

- [attendance-hours-classifier.md](attendance-hours-classifier.md)
- [hours-admin-student-view.md](hours-admin-student-view.md)
- [hours-event-registry.md](hours-event-registry.md)
