# Parent volunteer spots

**Who uses it:** parents (take and withdraw), coordinators (run a list), mentors (read), an overall coordinator
**Part of:** Team Portal
**Builds on:** accounts-parent-accounts.md, events-food-polls.md, season-meeting-calendar.md

## Why it exists

Parent volunteering (meals, field construction, camp help) was run on a free sign-up website: rows typed by hand every season, no link to the team's calendar or food orders, and no way to see which families had helped. A board member who ran it asked for the same thing inside the portal. This feature replaces it with dated spots that parents take from their phones, coordinators who can run one list each, a daily reminder, and a family view that shows who still needs a call.

## What it does

- A **list** is a named set of spots for a season. A **spot** is one dated need with a quantity, time window, place and instructions. A **slot** is one of a spot's places.
- Parents see a board of published lists, take a spot, and withdraw until the date. After the date they ask a coordinator.
- A **pairing** spot has two places meant for a returning family and a new family. Taking it fills the preferred place; if that is taken, the parent confirms once to take the other. Nothing is enforced beyond showing it, since a filled spot beats an empty one.
- A coordinator may enter a **named guest** (a grandparent, a neighbor with a truck) as text. Guests count toward capacity but get no email and never count toward a family's total.
- **Coordinators** are per list: any parent or staff member can coordinate one list without being able to act on another. An **overall coordinator** (staff with a special ability) creates lists and grants coordinators.
- **Templates** describe the usual shapes (a Saturday lunch, field construction). **Generate from the calendar** makes one spot per matching meeting day, skipping cancelled meetings, and never overwrites an existing spot, so adjust-then-regenerate is safe.
- A new list is **preview only** until published. A coordinator can sign people up on a draft; their emails wait until publish.
- **Record past help** adds off-season help (a summer camp, a lunch that had no spot) as a past-dated spot, with no email, so it counts toward the family total.
- **The call list** shows parents who ticked a matching interest at registration, split into free that week and already helping that week, fewest spots first. It never reserves a spot or appears to a parent.
- A **Needs People** view lists every unfilled spot in the next two weeks across the lists a person coordinates.
- A **family report** counts who is on track. One expectation applies per family (new families once a season, returning families twice), with an optional coordinator override that requires a reason.
- **Food order link:** a volunteer serving on a day sees that day's food poll head counts after it closes. A per-spot switch ("eats with the team") decides whether that person can also answer the poll.
- Parents choose how to be reached (message, text or either) once, shown only to people who may see contact details.
- Exports and a print page exist for coordinators.

## How it flows

1. An overall coordinator creates a list, adds coordinators, and either generates spots from templates and the calendar or adds them by hand.
2. A coordinator works through a short live checklist (describe it, add spots, add a co-coordinator, preview) and publishes.
3. Parents take spots; each gets a confirmation, and a reminder the day before.
4. Coordinators get a daily digest if something changed, and an immediate note when a volunteer withdraws within a week.
5. After a date, a coordinator marks no-shows (reversible) so the family report stays honest.

## Rules and edge cases

- **One central access rule.** Every action asks a single function who the person is and which list it concerns. When checks are scattered, the coordinator of one list eventually acts on another.
- **A full spot refuses even a coordinator,** with an offer to raise the quantity by one and add them.
- **Capacity is checked after insert.** The system inserts the held row, counts, and removes it if the spot is over, because a read-then-write check races. A person holds a spot once and a pairing place once.
- **Nothing is ever auto-removed.** Lowering a quantity below the held count shows "3 of 2" in amber and a person removes someone by hand. Cancelling keeps the rows as history, and deleting is allowed only with no assignments at all.
- **Email is transactional only.** One mail to one person about their own spot, plus a coordinator digest. There is no recruiting blast, and a test fails the build if bulk sending creeps in. Every send claims a unique key first so a retry cannot mail twice. A silenced email still logs "skipped" so a coordinator can see why.
- **A description-only edit sends nothing.**
- **Students see none of this.** They are who the meals are for. Under view-as everything is read only.
- **It is a report, not a requirement.** Wiring parent volunteering into the student checklist could feed a deadline hold, which is a policy decision nobody made.
- **Renaming a registration interest keeps the old text as an alias,** and unknown values are shown with a count, never silently dropped.
- **A stopped reminder job is easy to miss,** so the coordinator index shows when it last ran, amber then red.

## What it needs to remember

Lists (name, season, open or closed, published or draft), coordinators per list, spots (date, title, quantity, times, place, pairing, whether volunteers eat with the team, cancelled or not), assignments (person or guest name, held or withdrawn, who withdrew, no-show, a place in a pairing), templates, each parent's contact preference and email setting, and optional family overrides with a reason.

## What the screen looks like

```
+------------------------------------------------------------+
| Volunteer   Your spots (2)              [Email me reminders] |
+------------------------------------------------------------+
| Saturday lunch, Jan 17   2 of 2  (returning / new)  [Take]   |
| Field construction, Jan 24   1 of 6               [Take]     |
+------------------------------------------------------------+
Coordinator: Needs People  |  Participants | Families | Call list
```

## How to check it works

- [ ] Take the last place in a spot from two parent accounts at once and confirm only one succeeds.
- [ ] Make a list, add spots, preview it, and confirm parents see nothing until it is published.
- [ ] Lower a quantity below the held count and confirm nobody is removed.
- [ ] Negative check: the coordinator of list A cannot mark a no-show or edit anything on list B, and a student sees no volunteer pages.

## Related

- events-food-polls.md: the head counts a serving volunteer can read.
- staff-slack-tagging.md: tagging a week's volunteers in a Slack thread.
- season-meeting-calendar.md: generation from meeting days.
