# Driver Trainer: data model

Plain-language entities. No table or column names; a rebuilder picks its own.
Almost everything stays in the browser. Only saved runs live on a server (in
the team's portal database).

## Settings (in the browser)

The driver's choices: the four speed percentages, the robot model's tuning
(developer mode only), the axis and button mapping, the stick calibration, the
chosen field, view, station, and toggles (hints, ghost, head turn, sound), the
timed length, the last drill and its options, and whether saving is on.

## Saved layout (in the browser)

A name, a list of cones (each a spot on the field), a list of tape lines (each
two end spots), and an optional start pose with a heading. Exportable as a small
file and importable again.

## Run (in memory, then the log)

One attempt at a drill. Remembers the drill and its options, how long it was,
whether it ran out or was stopped, each count (legs, laps, figure 8s, cycles),
the time of each unit, each hit with its time and kind (wall, cone, tape), the
ghost's counts if it raced, and when it happened. Lives until the page closes,
unless the driver exports the log or saves the run.

## Saved run (on the server)

Remembers which account drove it, which board, whether markers were cones or
tape, the split times, each hit and when, the score and penalty seconds computed
by the server, the fastest unit, whether it was near the physical limit, and
when it was saved. Never stores sticks, only the result.

## Board

One of eight fixed groupings of drills whose units mean the same distance
(for example "vertical shuttle"). Not stored as data; a fixed list in the code,
shared by the trainer and the server so a saved run lands on the right one.

## Start slip

A short-lived record the server hands out when a timed run begins. It carries
who, which board, and the server's own time, and it is checked at save. It is
never a sign-in, and it is used once.

## Defense recording (a file)

A file of timed stick samples for one drill session, so it can be replayed
exactly. Holds no names.

## How they relate

```
Settings --- shape ---> Run ---(driver turns saving on)---> Saved run
Saved layout --- becomes the markers of ---> a Custom layout Run
Saved run --- belongs to ---> Board, and to ---> an account
Start slip --- must exist before ---> a Saved run
```

## Related

- [features/saved-runs-and-score-boards.md](features/saved-runs-and-score-boards.md)
- [features/custom-layouts.md](features/custom-layouts.md)
- `../shared/one-shared-database.md`
