# Event sign-ups (interest, then a confirmed spot)

**Who uses it:** students (sign up), mentors (manage), parents (read-only)
**Part of:** Team Portal
**Builds on:** nothing

## Why it exists

Some team activities, like helping run a younger-grade robotics program at a
partner school (a "pipeline" event) or a lower-stakes offseason competition,
have a limited number of spots and a prerequisite: a student should not take a
spot until they have finished the training that lets them help safely. Doing
this by invitation only, from a spreadsheet a mentor updates by hand, does not
scale and gives students no visibility into whether they are in or waiting.
This feature lets any interested student raise their hand immediately, then
automatically promotes them into a confirmed spot the moment they finish what
is required and a slot is open.

## What it does

- A mentor creates a sign-up event with one or more sessions (a specific date,
  a description, and how many spots it holds).
- A mentor can require finishing a specific set of training first (a "gate")
  before a student can hold a confirmed spot; some events have no gate and are
  simply first-come, first-served.
- Any student can mark themselves "interested" at any time, with no cap on how
  many people can be interested.
- Once a student finishes the required training (if any) and a spot is open,
  they are automatically moved from "interested" to "signed up." Whoever
  finished the requirement first gets the next open spot.
- A student can withdraw from either state at any time. Withdrawing from a
  confirmed spot immediately frees it for the next qualified, interested
  student.
- For events that place students at a specific partner site, a student can
  state a preferred location, and a mentor makes the final placement (school
  and team).
- A mentor can add or remove any student directly, overriding the gate and
  capacity, marking it as a manual addition.
- A mentor can import every currently confirmed student on a sign-up event
  directly onto that event's full roster (see
  [events-roster-and-lodging.md](events-roster-and-lodging.md)), which adds
  new names and lists exactly who was added, without ever removing anyone
  already on the roster.
- Parents see a read-only summary of their student's sign-ups; they take no
  action here.
- A drive can switch on **helpers do not use a spot**. Capacity then counts
  only students who still need their mentoring hours, and students who have
  already met them join as **helpers** with no limit. Rosters list students
  needing hours first, with an hours chip, and a student who reaches their
  hours later becomes a helper and frees a spot for the next qualified student.
- Sign-ups can close separately for each session, on a weekday and time
  before it ("the Tuesday before each Saturday meeting"), with the old
  drive-wide close date kept as an outer limit. The earlier of the two wins.
- Students, mentors and the hours pages show how many mentoring hours a
  student has approved, pending and scheduled through sign-ups, and the
  training progress grid can sort by who is short.
- A mentor can tag the signed-up and interested students for a session in
  a Slack thread (see [staff-slack-tagging.md](staff-slack-tagging.md)).
- On a kiosk set up for mentoring, today's session list shows as small
  badges beside students (see [staff-kiosk-mentoring-overlay.md](staff-kiosk-mentoring-overlay.md)).

## How it flows

1. A mentor creates the event, its sessions, and (if needed) which training
   must be finished first.
2. A student browses open events, sees what training is still missing (if
   any) with a direct link to finish it, and marks themselves interested.
3. Once the student finishes the required training, the system checks all
   open events on every relevant action (finishing a quiz, a mentor loading
   the admin page) and promotes qualified, interested students into open
   spots in the order they finished, not the order they raised their hand.
4. If the event uses placements, the student states a location preference;
   a mentor makes the actual assignment.
5. A mentor imports the final confirmed list into the event's full roster when
   it is time to plan travel and logistics.

## Rules and edge cases

- **Confirmation order is based on who finished the requirement first, not who
  clicked "interested" first.** A student who raises their hand early but
  finishes training late waits behind someone who raised their hand later but
  finished sooner. Ties are broken by who expressed interest first.
- **An event with no training requirement converts interest into a confirmed
  spot immediately**, making it plain first-come, first-served.
- **The training requirement is strict**: every single item in the required
  set must be done, whether or not it has technically "opened" yet for that
  student. There is no partial credit.
- **A student who later loses credit for a finished requirement (for example,
  a mentor corrects a mistaken approval) keeps their already-confirmed spot.**
  Conversion only runs forward, never backward.
- **A student on a membership hold (behind on other team deadlines) cannot
  take a new spot at all**, in either the interested or confirmed state, and
  is excluded from the pool the automatic promotion draws from. Withdrawing
  from a spot is always allowed for such a student, since it frees a spot for
  someone else.
- **Withdrawing and re-joining resets the tie-break time but keeps credit for
  already-finished training.** A student who withdraws and later changes their
  mind does not have to start over, but they go to the back of the interest
  order among equally-qualified students.
- **A closed event (past its deadline, or turned off) stops accepting new
  interest or promotions**, though a mentor's manual add or remove still
  works.
- **A younger student assigned to help at the same school they attend is
  blocked by default**, needing a mentor's explicit override, to avoid an
  awkward situation of a student "helping" at their own school in a role meant
  for an older mentor figure.
- **A helper is one shared definition** (a student who has met the mentoring
  requirement), used on the roster chip, the Slack list and the kiosk badge so
  they cannot disagree. No overflow is ever made of students who still need
  hours.
- **Moving a session's date re-runs the close rule,** because the weekday
  rule follows the date.
- The import-to-roster action only ever adds names; it is never able to remove
  someone already on the destination roster.

## What it needs to remember

For each sign-up event: its name, description, which training (if any) must be
finished first, and its closing date. For each session inside an event: a
date, a description, and how many spots it holds. For each student's entry on
a session: whether they are interested, confirmed, or have withdrawn, when
they expressed interest, when they finished the requirement (if any), and
(for placement events) their preferred location and the location a mentor
actually assigned.

## What the screen looks like

```
+--------------------------------------------------+
| Event Sign-Ups                                    |
+--------------------------------------------------+
| Fall Pipeline Meetings                              |
|  Missing: Safety Training  [Go finish it]           |
|  Session: Sat 10/4, 9am (3 of 10 spots)   [I'm in] |
+--------------------------------------------------+
| Offseason Competition                               |
|  No requirements                                    |
|  Session: 9/17 (Signed up!)             [Withdraw] |
+--------------------------------------------------+
```

## How to check it works

- [ ] Express interest as a student with an unfinished requirement and confirm
      the status shows "interested, waiting" rather than a confirmed spot.
- [ ] Finish the required training and confirm the student is automatically
      promoted the next time a relevant page loads, without a mentor doing
      anything.
- [ ] Withdraw a confirmed spot and confirm the next qualified, interested
      student is automatically promoted into it.
- [ ] As a student on a membership hold, confirm expressing new interest is
      blocked, but withdrawing an existing spot still works.
- [ ] Import the confirmed roster into the linked event twice in a row and
      confirm the second import adds nobody new and removes nobody.

## Related

- [events-roster-and-lodging.md](events-roster-and-lodging.md)
- [events-interest-polls.md](events-interest-polls.md)
