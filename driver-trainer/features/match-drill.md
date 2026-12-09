# The match drill

**Who uses it:** drivers, coaches
**Part of:** Driver Trainer
**Builds on:** [cycles-and-shooting.md](cycles-and-shooting.md), [defense-drill.md](defense-drill.md)

## Why it exists

Cycling alone is easy. A match has two partners and three opponents all
cycling through the same neutral zone, in the way. The Match drill gives the
driver traffic to read, so they learn to wait, to choose a lane, and to avoid
crashing, which a solo drill never teaches.

## What it does

- Runs a full match on the season field: the driver and two blue computer
  partners against three red computer robots, all cycling through the same
  neutral zone, with the Cycles drill's robot, buttons and scoring.
- Gives each computer robot a tier (from Poor to Elite) so the coach can build
  a weak or strong alliance.
- Follows the season's rhythm of the scoring goal going dark in turns: the
  driver's score button does nothing while their goal is dark, and a readout
  says how long until it changes. The coach picks who is dark first, random, or
  off.
- Shows robot hits (crashes the driver drove into), each alliance's cycles,
  every computer robot's count, and a Level row read against a typical robot of
  each tier in the same kind of match.

## How it flows

1. The coach picks the event level, the goal-dark option, and each robot's tier.
2. The match starts on the first stick movement and runs the full period.
3. The driver cycles through the traffic, waiting for the goal to light.
4. The results compare the two alliances and the driver's own level.

## Rules and edge cases

- **Computer robots see late and keep clear.** They see each other a short
  reaction delay late, keep a gap, never press into each other, and stand at
  points their alliance has not claimed. The first version deadlocked now and
  then; a bench that runs hundreds of matches checks it never does.
- **Tiers are fit to real data.** The lost time per tier was fit to official
  event results at an early event and at the championship, so a "Good" robot
  scores what a good robot really scores.
- **The dark windows are the game's rule, not the sim's.** The tier table came from a
  typical season; the trainer was told that this season has its alternating
  windows and the computer robots plan around them (bank game pieces, wait,
  then score).
- Computer robots' shots are drawn in the air and the goal's lights show which
  side is lit, so the driver can read the state of the match at a glance.
- No drill's numbers are saved or ranked from here.

## What it needs to remember

For a match: each robot's cycles, the driver's hits and count, and the final
level. Nothing persists past the page.

## What the screen looks like

```
+--------------------------------+
| Match   Event [Champs]  2:20   |
| Goal dark: yours for 14 s      |
| Blue 9 cycles  Red 11 cycles   |
| Robot hits 2                   |
| Level: Average                 |
+--------------------------------+
```

## How to check it works

- [ ] Score does nothing while the driver's goal is dark.
- [ ] A Poor red alliance scores less than an Elite one.
- [ ] Computer robots never stand still for more than a few seconds.
- [ ] Driving into a computer robot adds to the robot hits count.
- [ ] Setting the goal option to off removes the dark windows.

## Related

- [cycles-and-shooting.md](cycles-and-shooting.md)
- [../limitations-and-backlog.md](../limitations-and-backlog.md)
