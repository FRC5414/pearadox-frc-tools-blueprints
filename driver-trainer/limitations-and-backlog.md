# Driver Trainer: limitations and backlog

Honest gaps, in plain language. No dates, nothing security-related.

## Functional gaps

- **A simple robot model.** The robot is driven by a model of delay and grip, not
  a full physics engine with per-wheel friction. A physics version is planned,
  once the simple one has proven the drills.
- **Ramp and wall behavior is unverified.** Both come from the field's measured
  shape and plain physics, but no recorded practice has a clean ramp ride or
  wall hit to check against. The robot's frame catching on the ridge when
  crossing sideways at low speed is not modeled.
- **Cycles has no saved board.** Cycles, defense, and custom layouts cannot be
  saved or ranked; the rules for a fair Cycles board are still settling. The
  ladder's last step has nothing to earn past it.
- **Moving shots miss by the solver's own design.** This matches the robot
  today. A robot-code fix would flow back into the sim.
- **The computer robots are a first pass.** Match traffic does not deadlock in
  the bench but is not yet judged against real matches. Aspects left: the shot
  details (pose error, wheel sag, hood lag), lobbing, and bounces.
- **The ladder and goal levels are guesses.** The 30 percent unlock bar and the
  80 percent goal share wait on students using them.
- **No replay of a driver's own best run**, no spin-move ghost, and no ghost
  for custom layouts.
- **No manual look around.** The head turns on its own; there is no stick for
  looking, and no phone headset mode.
- **Other seasons have flatter fields.** Only the current season's field has a
  full 3D model of its structures; older seasons show the flat floor image.
- **No sound on wall hits**, and the folded panel sections do not remember
  which are open.
- **The offline file shows a flat field.** The 3D structures load from a
  separate file that a page opened from disk cannot reach.
- **No end-to-end check with a real student account.** The first drive by a
  student on the live site and a check against the real portal remain to be
  done.

## Ideas we have not started

- A kickoff kit: a fast cycle calculator for a new game that reads the same
  season file and tier table, and a timed dry run of a past game's season.
- Driving the team's actual robot program in a desktop simulator from the
  browser, instead of a copy of its steps.
- A "do not save this one" button, and replaying a run on the server from the
  sticks.
- A school-network check with a pad, and an offline copy on the drive station
  laptop.
- A changelog feed for the portal's tool page.

## Related

- [how-we-built-it.md](how-we-built-it.md)
- [features/README.md](features/README.md)
