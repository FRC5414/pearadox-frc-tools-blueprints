# Pit scouting pairs

**Who uses it:** schedule leads and mentors (setup); students (viewing their
pair and their team groups)
**Part of:** Competition Scheduler
**Builds on:** [set-up-an-event.md](set-up-an-event.md),
[generate-a-schedule.md](generate-a-schedule.md)

## Why it exists

Pit scouting has always run differently from the rest of the event: shorter
shifts, an experienced person paired with someone learning the job, and a
partition of the event's teams into groups so every pit gets visited without
two pairs covering the same one. The old spreadsheets tracked pairs and team
groups on side sheets disconnected from the main grid. This tool builds
pairing directly into a job's seats and gives the team-group list its own
place for students to check on the day.

## What it does

- A job can be marked as a pairing job: its seats come in twos, one
  experienced ("veteran") seat and one learning seat per pair, shown
  clearly labeled in the grid.
- When choosing someone's role preferences, a lead can optionally mark them
  as specifically a veteran or a learner for a pairing job; leaving it
  unmarked means the generator can place that person into either half of a
  pair.
- The generator fills pairing seats the same way as any other job, but
  prefers to put an explicitly-marked veteran in a veteran seat and a
  marked learner in a learner seat, only falling back to an unmarked person
  when it needs to.
- A live warning flags any time slot where only one half of a pair is
  filled (a lone learner or a lone veteran with no partner), separate from
  the ordinary coverage warning for an empty seat.
- Leads maintain a list of pit-scout team groups: group one covers these
  team numbers, group two covers those, and so on, entered once per event
  and shown to students once the schedule is published.
- Once published, students see their own pairing shift and the full list of
  team groups on their event page, so they know both when to scout and
  which pits are theirs.

## How it flows

1. A lead marks a job as a pairing job while setting it up, sized to an
   even number of seats (one pair per two seats).
2. When entering role preferences, a lead optionally tags each person as a
   veteran or a learner for that job; anyone left untagged can fill either
   half.
3. Generating the schedule fills veteran and learner seats, favoring tagged
   people for their matching half.
4. Separately, a lead lists which team numbers each scout group is
   responsible for.
5. After publishing, a student opens their event page and finds their
   pairing shift alongside the team-group list, both on the same tab.

## Rules and edge cases

- Pairing is per seat position, not per person: the app tells veteran and
  learner seats apart by their position within the job (first of the pair
  versus second), so a job's seat count should stay even for every pair to
  have both halves.
- A person tagged as a veteran can still be placed in a learner seat, and
  vice versa, if nobody untagged is free; the tag is a preference for the
  generator, not a hard restriction on where someone can sit.
- The half-filled-pair warning is separate from an ordinary coverage
  warning: an empty pairing seat can trigger both a "below capacity"
  warning and a "pair is unbalanced" warning for the same slot, since they
  describe two different things worth noticing.
- Team groups are just a list of numbers typed in by a lead; the app does
  not check them against anything else, since a pit map is a physical layout
  decision the team makes at the venue, not something the schedule needs to
  understand.
- The scouting tab on a student's event page only appears at all when the
  published event actually has a pairing job or a team-group list; an event
  with neither shows only the ordinary schedule tabs.

## What it needs to remember

For a pairing job: which of its seats are the "experienced" half and which
are the "learner" half of each pair. For a person's role preference on that
job: whether they are specifically tagged as a veteran or a learner, or left
open to either. Separately, for the event as a whole: a list of scout
groups, each with a name and the team numbers it covers.

## What the screen looks like

```
+--------------------------------------------------+
| Pit-scout team groups                 [Add group] |
+--------------------------------------------------+
| Group 1: 5414, 118, 624                            |
| Group 2: 254, 1114                                 |
+--------------------------------------------------+
```

```
+--------------------------------------------------+
| Scouting                       [My schedule][Full] |
+--------------------------------------------------+
| Team groups                                        |
|  Group 1: 5414, 118, 624                            |
+--------------------------------------------------+
| Scouting pairs                                     |
|  Pit Scouts, Day 1                                  |
|   9:00-9:30  Pair 1: Chien (vet) + Mae (learner)    |
|   9:30-10:00 Pair 1: Chien (vet) + open (learner)   |
+--------------------------------------------------+
```

## How to check it works

- [ ] Mark a job as pairing with four seats, tag one person as a veteran and
      another as a learner, generate, and confirm they land in their
      matching seat halves when both are free.
- [ ] Leave a learner seat open on purpose and confirm the app shows a
      pairing warning distinct from an ordinary coverage warning.
- [ ] Add a team group with a few team numbers, publish the event, and
      confirm a student's scouting tab shows that group.
- [ ] Confirm an event with no pairing job and no team groups shows no
      scouting tab at all on a student's event page.

## Related

- [generate-a-schedule.md](generate-a-schedule.md)
- [see-your-schedule-at-the-event.md](see-your-schedule-at-the-event.md)
- [set-role-preferences.md](set-role-preferences.md)
