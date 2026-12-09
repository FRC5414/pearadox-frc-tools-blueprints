# Competition interest polls and travel team selection

**Who uses it:** students (answer), parents (read only), mentors and committee members with the travel ability (select)
**Part of:** Team Portal
**Builds on:** events-interest-polls.md, events-roster-and-lodging.md, requirements-deadline-holds.md

## Why it exists

Choosing who travels to each competition used to mean asking in chat and tallying replies by hand. Mentors needed to know, per competition, who is interested and truly available, then to build a balanced travel team and to notice when someone's plans changed after they were picked. This feature collects one structured answer per competition per student and gives staff a selection page that turns those answers into a travel team.

## What it does

- A poll can be of a second kind: **one answer per option**. The options are the competitions (two district events, a district championship, a world championship). Each student chooses one of four fixed answers per competition: available, interested but with a short conflict (under a day), interested but unsure, or not going.
- Answers are saved by a fixed code, so rewording a label never orphans old answers. The poll covers every competition at once and stays open late so students can update.
- The audience is every active student who has no deadline hold, recomputed on every read.
- A student answers on a phone-first page with a card per competition and four large tap targets, one Save for the whole poll, enabled only when every competition has an answer.
- A parent sees a read-only block on each linked student's card with the student's answer per competition. Parents never see picks, core marks or counts.
- Staff open a **selection page** per poll: a card per competition showing picked against a soft cap (a guide that turns amber and red, never a block), counts per answer, **Pick everyone Available**, a travel event picker and **Import picks to event**.
- A grid lists every student with their answer per competition and a pick tick. Staff may pick on any answer on purpose.
- Balance tools help build a fair team: filters and counts by grade, first-year versus veteran, and primary and secondary pod role, with a "picked so far" breakdown per competition.
- **Core students** are marked once. Marking one picks them for every competition not yet imported where they answered available, and later when they change an answer to available.
- A feed of **changed answers** shows who changed what, flags the ones who are picked, and keeps a count in the staff menu.

## How it flows

1. An admin or sign-up manager creates the poll with the competitions as options and a close date after the last competition.
2. Students answer; a first answer to a card is not a change and is never logged.
3. Staff pick, mark core students and watch the balance counts.
4. Once the travel event exists, staff link it and press Import. This adds picks to that event's roster, never removes anyone, and names any picked student who left the audience.
5. After import, core marks no longer add picks to that competition. Fees, forms and days stay on the event's own travel checklist.

## Rules and edge cases

- **Interest only.** No requirement is created and nothing blocks anyone. Staff chase unanswered students with the poll's missing list.
- **Picks are staff-only until imported.** Students and parents never learn who was picked.
- **Nothing un-picks automatically.** A picked student who changes to not going stays picked, and the change shows in the feed for a person to act on.
- **Answers live apart from the ranked-poll answers on purpose.** Another tool reads the ranked answers and expects a list, so the new kind uses its own storage and the old one is untouched.
- **Staff email, throttled.** A picked student changing a picked competition's answer emails the travel staff, at most once per student per poll per hour. Nothing here emails a student or parent.
- **A student who loses eligibility after being picked** stays at the bottom, greyed, and is skipped on import.
- **Committee members see no pod roles** in the balance tools, matching the rule on pods; they still see grade and years.
- Fail soft: before the database additions exist, polls read as the ranked kind and the selection page says it needs an update.

## What it needs to remember

Per poll: its kind. Per student per poll: an answer code for each competition. Per competition option: its soft cap, linked event and whether it was imported. Per pick: who, and whether it came from a core mark. A core list per poll. A log of answer changes with whether staff were emailed, and each staff member's "seen up to" moment.

## What the screen looks like

```
+----------------------------------------------------------------+
| Travel selection: Season competitions        [Mark all seen (3)]|
+----------------------------------------------------------------+
| District A  picked 31 / 40   Avail 44  Short 6  Unsure 9  No 12 |
|   [Pick everyone Available]  Event: [pick one v] [Import picks] |
+----------------------------------------------------------------+
| Show: [All v] Filter: [Picked v] Grade [v] Years [v] Role [v]   |
| Core | Name          | District A      | District B | ...       |
|  [x] | A. Lovelace   | Available [x]   | Unsure [ ] |           |
+----------------------------------------------------------------+
| Changed answers: G. Hopper changed District A to Not going (Picked)|
+----------------------------------------------------------------+
```

## How to check it works

- [ ] As a student, leave one competition blank and confirm Save stays off.
- [ ] As staff, press Pick everyone Available twice and confirm nothing is duplicated.
- [ ] Mark a student core, then have them change an answer to available, and confirm they are picked.
- [ ] Import picks to an event, import again after one more pick, and confirm only the new pick is added.
- [ ] Negative check: a parent and a student never see picks or core marks.

## Related

- events-interest-polls.md: the ranked kind this extends.
- events-roster-and-lodging.md: where imported picks land.
- pods-sign-up-and-board.md: where the pod role filters come from.
