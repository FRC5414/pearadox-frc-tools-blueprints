# The ghost and goals

**Who uses it:** drivers, coaches
**Part of:** Driver Trainer
**Builds on:** [curriculum-drills.md](curriculum-drills.md), [timed-runs-and-run-log.md](timed-runs-and-run-log.md)

## Why it exists

A new driver does not know what "good" looks like. A time of 48 legs means
nothing without something to compare it to. The ghost is a computer driver that
runs the same drill as fast as the robot allows with a clean line, so a driver
can watch the best line and race it.

## What it does

- A translucent second robot and a thin dashed line show the ghost's driven
  line. While the driver waits at the start, it previews the drill on a loop.
  When the run starts, it lines up and races.
- When the run stops or time runs out, the ghost freezes where it is.
- A small block under the metrics shows the ghost's first counts beside the
  driver's, so "you 6 legs, ghost 9" reads at a glance.
- Each main drill ends its results with a **Goal** row: a count to reach over
  the timed run, set at a share of the ghost's pace. Before the run it reads
  like "48 legs in 2:00 (80% of the ghost's 60)", while driving "on pace for
  31", at the end "goal met" or "not met".
- On defense drills, the goal is a time per attempt taken from the quickest of
  the ghost's demonstration moves.
- Free drive and custom layouts have no ghost and no goal.

## How it flows

1. The driver ticks Ghost (or presses its key).
2. The ghost previews while the timer is armed.
3. The run starts and the ghost races.
4. At the end, the Goal row says met or not, and both counts are logged.

## Rules and edge cases

- **The ghost is the same simulation with a computer on the sticks.** It has
  its own copy of the world and passes through the same drive steps, the same
  robot model, the same ramps and walls. If it could do something the robot
  cannot, the goal would be dishonest. This is the one rule that makes it
  worth trusting.
- The ghost is not solid: it never touches the driver's robot, the markers, or
  any count.
- The goal follows the current settings. Lower the top speed and the goal drops
  with it, because it is a share of what the ghost does at those settings.
- The ghost's path planning, speed plan and tuning run once per setup, so
  the panel says "working out its line" while it does. If no clean line
  exists for a setup, the panel says so and draws nothing.
- Every placement, orientation and mirror of the four main drills is driven
  headlessly by the tests for a full run with zero hits, so the ghost can
  never be left stuck in a corner.
- The share used for the goal (80 percent) is a starting guess; it is to be
  revisited once students have driven against it.

## What it needs to remember

The ghost's planned line and speed plan for the current setup, its running
counts, and the driver's Ghost tick (saved with the drill choice).

## What the screen looks like

The ghost drawn as a see-through robot beside the driver's, and a Goal row in
the results.

```
+--------------------------------+
| Legs         you 31  ghost 36  |
| Goal: on pace for 31           |
|   (80% of the ghost's 60)      |
+--------------------------------+
```

## How to check it works

- [ ] With Ghost on, the ghost loops while waiting and races when you start.
- [ ] Lowering max speed lowers the Goal count.
- [ ] The ghost never changes your hit count by touching you.
- [ ] Free drive shows no Ghost option.
- [ ] A run that beats the goal says goal met, one that does not says not met.

## Related

- [defense-drill.md](defense-drill.md)
- [../how-we-built-it.md](../how-we-built-it.md)
