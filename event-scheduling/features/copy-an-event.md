# Copy an event

**Who uses it:** mentors and admins
**Part of:** Competition Scheduler
**Builds on:** [set-up-an-event.md](set-up-an-event.md)

## Why it exists

The old spreadsheets were always built by copy-pasting last event's file and
editing it, which is a fine way to start a new schedule, and a bad way to
keep a stable domain vocabulary or make sure the copy did not also carry
over the old event's actual assignments. Copying an event here does what
made the old habit useful (reuse a working structure) without the part that
made it risky (accidentally reusing someone's old shifts as if they were
this weekend's).

## What it does

- From the event list, a lead copies any existing event into a brand-new
  draft event with its own name, its own short web address word, and its
  own season.
- The copy brings along the days, the agenda notes, and every job with its
  seat counts and switches.
- A lead can optionally also bring along the roster and everyone's role
  preferences, or start the new event with an empty roster.
- The copy never brings along the actual schedule: no assignments, no
  availability, no scouting pairs or team groups. Those describe one
  specific weekend and start fresh every time.
- If anything about the copy fails partway through, the app removes the
  half-made copy rather than leaving a broken event behind.

## How it flows

1. A lead finds an existing event on the event list and chooses to copy it.
2. The lead gives the new event a name, a season, and a short web address
   word, and decides whether to also copy the roster and role preferences.
3. The app creates a new draft event with the copied days, agenda, and
   jobs, ready for the lead to adjust dates and details in setup.
4. From there, the new event goes through the same steps as any other:
   confirm or adjust the roster, availability, and role preferences, then
   generate.

## Rules and edge cases

- Dates on copied days are not automatically shifted to a new weekend; a
  lead updates them in setup after copying.
- Copying the roster brings along each person's job choices, but not their
  availability, since availability describes one specific weekend and is
  never safe to assume carries forward.
- A copy is always created as a fresh draft, regardless of whether the
  original event it came from was a draft or already published.
- The new event's short web address word must be unique across every event,
  the same rule as creating an event from scratch; the app will not let two
  events share one.

## What it needs to remember

Nothing beyond what setting up an event already remembers; copying is just
a shortcut that fills in a new event's days, agenda, and jobs (and
optionally its roster and role preferences) from an existing one instead of
starting blank.

## What the screen looks like

```
+--------------------------------------------------+
| Copying Rally 2026:                               |
| days, agenda, and jobs come along; the schedule    |
| itself does not.                                   |
+--------------------------------------------------+
| Name: [ Rally 2027                    ]            |
| Web address word: [ remix2027         ]            |
| Season: [ 2027 ]                                    |
| [x] Copy the roster and role preferences too       |
+--------------------------------------------------+
|                    [Copy event]   [Cancel]         |
+--------------------------------------------------+
```

## How to check it works

- [ ] Copy an event with the roster option checked and confirm the new
      event's roster and role preferences match the original, while its
      schedule grid is completely empty.
- [ ] Copy an event with the roster option unchecked and confirm the new
      event has the same jobs but no people on it at all.
- [ ] Try to give the copy the same web address word as an existing event
      and confirm the app refuses and explains why.

## Related

- [set-up-an-event.md](set-up-an-event.md)
- [set-role-preferences.md](set-role-preferences.md)
