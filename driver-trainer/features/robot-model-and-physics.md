# The robot model and the field's physics

**Who uses it:** drivers; mentors who tune the model
**Part of:** Driver Trainer
**Builds on:** [drive-like-the-robot.md](drive-like-the-robot.md)

## Why it exists

The drive steps decide what the robot is told to do. The robot model decides
what the robot actually does about it: how long the wheels take to follow, how
hard the carpet lets it accelerate, what happens when it hits a wall. Getting
this right is what makes a drill time in the trainer mean something on the
real field.

## What it does

- Moves a swerve robot with the real robot's top speed, top acceleration, wheel
  layout and drive base size, copied from the robot code.
- Models the delay and lag between a command and the wheels, the build-up of
  motor speed, a grip limit set by the carpet, and a cap on turning speed.
- Treats the bumpers as the thing that collides, with a robot size setting.
- Makes field walls and solid field structures bounce the robot back with a
  share of its speed, turn it square when one corner hits, and slow it when it
  slides along a wall. A gentle touch does not bounce.
- Treats the low tunnels near the side walls as open floor, lets the robot
  pass between the legs of the climbing structures when its bumpers fit, and
  makes the ramps tilt the robot, slow a slow crossing, and let a fast one
  leave the floor and coast with no grip until it lands.
- Draws the real robot's CAD model in the 3D view, with bumpers added by the
  app. If the model fails to load, a plain box stands in.
- Counts every crash as one wall hit, with a short re-arm so a bounce that
  touches three times is one hit.

## How it flows

1. A mentor drives the real robot in practice with logging on.
2. They fit the model's few settings to the log: how fast it reaches speed, how
   far it slides after the stick is released, how fast it turns.
3. The defaults in the trainer become those fitted numbers.
4. After the robot's drive gains change, the same fit is repeated.

## Rules and edge cases

- **Fit to the robot's logs, do not guess.** A first version looked plausible
  and was wrong in acceleration, slide distance, and turn rate. A day of
  practice logs fixed all three, and a test now drives the real pipeline and
  checks it lands on the measured numbers.
- **Say what is not measured.** The wall bounce and the ramp flight come from
  the field's measured shape and plain physics, but no recorded practice has a
  clean ramp ride or wall hit to check them against. The docs say so.
- **A hidden developer mode shows the tuning controls.** Without it the model
  always drives at its defaults, so a student cannot accidentally leave a
  tuned value in place and a saved run never depends on one.
- The carpet's grip default matches the practice floor, with the competition
  carpet's number named in the hint.
- Keep the model behind a plain interface so a future physics-engine version
  can replace the simple one without touching a single drill.

## What it needs to remember

The model's settings (delay, lag, grip, wall bounce percent, robot size) live
in the browser. The field's solid shapes and ramps are fixed data measured from
the field's own 3D model.

## What the screen looks like

A folded "Robot model" section, visible only in the developer mode, with each
setting, its default, and a button to restore defaults.

```
+--------------------------------+
| Robot model (developer mode)   |
|  Wall bounce %       [  25 ]   |
|  Traction (ft/s^2)   [  20 ]   |
|  Robot size          [  34 ]   |
|  [Robot defaults]              |
+--------------------------------+
```

## How to check it works

- [ ] At full stick the robot reaches the speed the fitted model says, not an
      instant jump.
- [ ] Releasing the stick, the robot coasts a short distance before stopping.
- [ ] Driving into a wall with Wall bounce at 0 stops it dead; at 25 it comes
      back slowly.
- [ ] Crossing a ramp slowly tilts and slows the robot; crossing fast sends it
      briefly airborne.
- [ ] Changing a setting in developer mode does nothing for someone without it.

## Related

- [drive-like-the-robot.md](drive-like-the-robot.md)
- [fields-and-views.md](fields-and-views.md)
- [../how-we-built-it.md](../how-we-built-it.md)
