# Season readiness: "Required for Spring" and the ready lists

**Who uses it:** mentors and admins with roster access
**Part of:** Team Portal
**Builds on:** requirements-engine.md, requirements-deadline-holds.md, requirements-deadline-reminders.md

## Why it exists

Twice a year the team needs one list: who has finished everything, and who has not, with their email and their parents' email. Progress was spread over four deadline tabs, an application review grid, a mini project queue and an hours queue. Building one answer meant stitching them by hand. This tab gives each student a "Ready" dot and one dot per group of requirements, with the reason behind any dot that is not green.

## What it does

- A tab on the training progress page, beside the four deadline tabs, lists every active student with a **Ready** dot and one dot per group: fall requirements, fees, pipeline prep, mini project, approved application, TIGERs events, mentoring hours, and an "other" group that appears only when some active requirement fits nowhere else.
- Dots are green (done), amber (the student did their part and a mentor still has to act: review, accept, verify or confirm), red (the student still owes something), grey dash (does not apply, such as a first-year's mini project) or grey question mark (could not be read).
- Each dot is a button. Hover or tap shows plain-language detail ("1 of 3 verified, 1 waiting for review").
- "Ready" is green only when every applicable group is green, amber when nothing is red and at least one is amber, red otherwise.
- Counts at the top (ready, waiting on mentors, not ready, missed deadlines) double as filters. Clicking a column header cycles a filter for that group.
- Tick boxes and buttons copy student emails, parent emails, both, names, or "what is missing" lines for pasting into chat or a sheet. With nothing ticked a button acts on every row shown, and its label says how many.
- A "not continuing" email draft opens a panel built like the reminders page, with recipients taken from the not-ready rows.
- Students who missed a deadline are listed apart with their own pill, and a way to copy only their emails.
- The four deadline tabs gain the same copy buttons and the missed-deadline pill, so "ready for fall" is just a filter on an earlier tab.

## How it flows

1. A mentor opens the tab in early winter and filters to not ready.
2. They hover amber and red dots to see what is missing, then copy the lists they need.
3. They open the draft panel for the students not continuing, edit it, and send it themselves.
4. As mentors clear their queues, amber dots turn green live.

## Rules and edge cases

- **Stricter than "done".** Fall means everything due by the first deadline with the application submitted and the mini project proposal approved. Spring means everything, with the application accepted and the mini project write-up accepted and no open "needs more work" mark.
- **Hours count only when verified. Fees count only when confirmed,** though a waived fee is done.
- **The resolver stays the only owner of completion.** This view adds stricter rules on top and never re-reads raw completion records, so it cannot disagree with a student's own view.
- **Every active requirement lands in exactly one group.** A test fails if one lands in none or two. The "other" group exists so a requirement added next season can never be silently left out of Ready.
- **Never green on a failed read.** If the application decisions or mini project states cannot be loaded, that column is unknown for everyone, Ready is unknown, and a banner says what could not be read.
- **Ready is live, not frozen at a deadline.** A student who finishes late turns green. Whether a late finish counts is a human decision made by ticking rows and the holds tool.
- **What a non-reviewer sees about the application is generic.** Only someone with review access reads the specific reason (changes requested, not approved). No score, note or first-pass data is ever shown.
- **The email is a draft to copy.** Nothing here sends to students or parents.
- **Family addresses** come from the guardians on every linked account, trimmed and de-duplicated. A line says how many selected students have no email on file.
- Groups key off the deadline group and type, never a date, so rolling to a new season needs no code change.

## What it needs to remember

Nothing of its own. Every dot is computed live from requirement status, application decisions, mini project states, hour verification states and fee confirmations.

## What the screen looks like

```
+----------------------------------------------------------------+
| Required for Spring    Everything due by <latest due date>       |
| [Ready 41] [Waiting on mentors 17] [Not ready 30] [Missed 6]     |
+----------------------------------------------------------------+
| [] Name        Yr   Ready Fall Fee Pipe Mini App  TIGERs Mentor  |
| [] A. Lovelace Vet   (o)   (o)  (o)  (o)  (~)  (o)  (o)    (x)    |
+----------------------------------------------------------------+
| [Copy student emails (12)] [Copy parent emails] [Copy both]       |
| [Copy what's missing] [Draft "not continuing" email]              |
+----------------------------------------------------------------+
```

## How to check it works

- [ ] Hover a red dot and confirm the detail names exactly what is missing.
- [ ] Accept a student's application and confirm that dot goes from amber to green without a reload on the next visit.
- [ ] Add a new requirement with an odd deadline group and confirm it shows in the "other" group.
- [ ] Negative check: a viewer without review access never sees why an application is not approved.

## Related

- requirements-engine.md, requirements-deadline-holds.md, requirements-deadline-reminders.md
- staff-slack-tagging.md: the same grid can tag students who are missing a requirement.
