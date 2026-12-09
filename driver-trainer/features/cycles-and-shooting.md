# Cycles and shooting

**Who uses it:** drivers, coaches
**Part of:** Driver Trainer
**Builds on:** [curriculum-drills.md](curriculum-drills.md), [timed-runs-and-run-log.md](timed-runs-and-run-log.md)

## Why it exists

The four basic drills train driving. A match is not driving; it is a repeating
job: collect game pieces, drive to the scoring zone, shoot, come back. The
Cycles drill puts that job on the field so a driver learns the pace and the
habits (drive intake first, score from the best spot, plan the trip home) that
decide how many a robot scores.

## What it does

- Models a collect and score loop on the season field: collect in the neutral
  zone while holding intake until the hopper fills, then hold score in the
  scoring zone to shoot the load.
- Fills the hopper only when the robot moves intake first, within a set angle
  of where the intake faces. Backward, sideways, and spinning in place fill
  nothing.
- Shoots the way the robot's own code aims: a turret turns toward the goal, and
  game pieces fly from it along a path. A line on the field shows where the
  turret points.
- Counts a full load scored from the "happy circle" (the spot where the robot
  shoots best) and a half load from elsewhere in the zone. A **Landed** row
  shows how many of the shots went in.
- Shows cycle count to a tenth, what the robot carries, last and best cycle
  times, wall hits, and a **Level** read from a tier table (from Poor up to
  Elite) against the driver's pace.
- Has event levels (an early-season event and the championship), which change
  the pace the tiers expect.
- Offers a **Defender box**: a red robot guards the scoring goal on the way
  home, waits while you are home, and the results add crossings, contact,
  pushing, and pin fouls.
- Lets the driver play the defender against a computer cycler instead.
- Controller buttons mirror the robot's: hold left bumper for intake, right
  bumper for score.

## How it flows

1. The driver starts at the near end and drives to the neutral zone.
2. They hold intake and drive intake first until the hopper is full.
3. They drive to the scoring zone and hold score; pieces fly and land.
4. They return, and the cycle counter ticks up.
5. At the end, the Level row compares their pace with each tier's.

## Rules and edge cases

- **The shot is a port of the robot's shot solver.** The same tables, latency,
  and acceleration filter run in the trainer, and tests carry a recorded
  match's worth of loops to show it matches. The flight of the piece through
  the air is the sim's own physics, and the solver is never tweaked to make
  the piece land.
- **Moving shots can miss, and that is honest.** The solver's own design means
  a moving shot may miss, and the sim shows it. A finding to bring back to the
  robot code, not a bug to hide.
- **Tiers come from real match data.** The pace for each tier was fit to the
  field system's public results for official events and to video of the best
  alliances at the championship, because no one robot's practice is "average".
- The turret has a wrap and a lag, as the real turret does.
- The intake direction rule exists because early versions let a robot fill by
  driving backward, which no real robot does.
- Cycles have no saved board yet; the rules are still settling.

## What it needs to remember

For each cycle: collect time, load size, where it was scored from, how many
landed, and the trip's contacts and pins.

## What the screen looks like

```
+--------------------------------+
| Cycles   Event: [Champs]       |
| Cycles 3.5   Carrying 22 / 50  |
| Landed 41 of 44                |
| Last 31.2 s   Best 28.9 s      |
| Level: Good (2:20 pace)        |
| [x] Defender  Opponent [Easy]  |
+--------------------------------+
```

## How to check it works

- [ ] Driving sideways with intake held fills nothing.
- [ ] Scoring from the happy circle counts a full load.
- [ ] A moving robot's shots miss more than a still robot's.
- [ ] The Level row changes if the driver slows down.
- [ ] With the Defender box on, the red robot waits in front of the goal.

## Related

- [match-drill.md](match-drill.md)
- [defense-drill.md](defense-drill.md)
- [../how-we-built-it.md](../how-we-built-it.md)
