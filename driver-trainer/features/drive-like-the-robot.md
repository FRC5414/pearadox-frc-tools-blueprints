# Driving like the real robot

**Who uses it:** drivers (students and mentors)
**Part of:** Driver Trainer
**Builds on:** nothing

## Why it exists

A simulator that feels different from the robot teaches the wrong habits. The
team's drive code takes the raw stick values and turns them into a robot
command in several steps: a small dead area in the middle of the stick, a
squaring curve so small pushes are gentle, a limit on how fast the command may
change, and a cutoff that stops the robot when the stick is pushed past a set
point. The trainer runs the sticks through a copy of those same steps, so what
the hands learn here carries to the real robot.

## What it does

- Reads an Xbox controller (or any standard gamepad) and drives a swerve robot
  with the left stick for movement and the right stick for turning.
- Drives field relative: pushing forward always means "downfield", whichever
  way the robot is facing, exactly like the real robot.
- Offers the same four dashboard percentages the robot has: top speed, top
  acceleration, top turning speed, and the stick cutoff. Any lowered value is
  named in the panel heading so nobody forgets they changed it.
- Lets a driver remap axes and buttons, invert any input, and pick which pad to
  use when two are connected. A pad that is not an Xbox controller shows the
  name of whatever button is held, so the right entry is easy to find.
- Offers a stick calibration step that records the rim of the driver's own
  stick, because a real stick reaches a rounded square, not a circle.
- Has a keyboard fallback for people without a pad, with keys for move, turn,
  start or stop, reset, and hiding the panel.
- Maps controller buttons to start and stop a run and to reset it.

## How it flows

1. The driver plugs in a pad and presses any button once so the browser sees it.
2. They push the left stick; the robot moves, and the first stick movement
   starts the timer for the current drill.
3. They change a speed limit if a coach asked them to practice slower.
4. If the cutoff trips on diagonals, they run calibration, which records the
   stick's real travel and corrects for it before the drive steps run.
5. Reset puts the robot back at the drill's start.

## Rules and edge cases

- **The drive steps are a port, not a design.** Anyone tempted to "improve"
  the feel must not. When the robot code changes, the copy and its tests
  change in the same task. The sim is never the source of truth for drive feel.
- **Prove the port against the robot's own logs.** The team replayed the raw
  stick values from recorded practice sessions through the copy and compared
  its commands with what the robot logged, cycle by cycle. Agreement was
  within a hair on all but a rounding sliver, which is what "faithful" means.
- Sign conventions matter: forward is the negative of the stick's vertical
  axis, left is the negative of the horizontal axis. Get one wrong and the
  robot mirrors.
- The robot flips the driver's frame by half a turn on the red alliance. The
  trainer must too, or replays disagree by exactly a sign.
- When the four wheel speeds would exceed the top wheel speed, all four are
  scaled down by the same factor. Missing this made the sim turn faster than
  the robot while moving.
- Calibration is a sim-side aid placed before the drive steps. The drive steps
  themselves stay untouched. (The robot code later got its own calibration.)
- Keyboard driving is allowed but marks a run as not savable (see
  [saved-runs-and-score-boards.md](saved-runs-and-score-boards.md)).

## What it needs to remember

Only settings in the browser: the four percentages, the axis and button
mapping, the calibration of the driver's stick, and whether panel sections are
open. Nothing is stored on a server.

## What the screen looks like

A folded "Speed limits" section, a "Controller" section with a live stick plot
and a Calibrate button, and a "Help and shortcuts" section.

```
+--------------------------------+
| Speed limits (lowered: speed)  |
|  Max speed %        [ 100 ]    |
|  Max acceleration % [ 100 ]    |
|  Max rotation %     [ 100 ]    |
|  Stick cutoff %     [  90 ]    |
+--------------------------------+
| Controller: Pad 1  [Calibrate] |
|  stick plot  (o)   Pressed: A  |
+--------------------------------+
```

## How to check it works

- [ ] Pushing the left stick forward drives away from the driver station, even
      after the robot has been turned around.
- [ ] Lowering max speed to 50 visibly halves the top speed.
- [ ] Calibrating, then pushing diagonally, shows a magnitude that no longer
      exceeds the circle.
- [ ] Unplugging the pad does not crash the page, and the keyboard still works.
- [ ] A run driven partly on the keyboard says it will not be saved.

## Related

- [robot-model-and-physics.md](robot-model-and-physics.md)
- [../how-we-built-it.md](../how-we-built-it.md)
