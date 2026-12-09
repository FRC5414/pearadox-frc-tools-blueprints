# Driver Trainer: how we built it

## The stack

- A static website: TypeScript, a bundler (Vite), three.js for the 3D view, and
  a plain 2D canvas for the top-down view. There is no server of its own.
- Hosted free on the team's domain, because some school networks block the
  hosting service's default address.
- An optional connection to the team portal, only for saved runs and the
  student's ladder. Sign-in is the portal's own cookie, shared across the team
  domain. See `../shared/accounts-and-single-sign-on.md`.
- A build that produces one self-contained file so the trainer runs with no
  network.
- A test suite that runs the whole simulation without a screen, plus
  occasional headless browser checks.

## Decisions worth copying

- **Port the robot's stick handling, do not design drive feel.** The first
  instinct is to make something that "feels good". It is the wrong job: the
  point is that the hands learn what the robot will do. So the deadband,
  squaring, acceleration limit and cutoff are a line-by-line copy of the robot
  code, with the robot's own names, and the rule is that when the robot code
  changes the copy and its tests change in the same task.
- **Prove the port against logs.** The team replayed raw stick values from
  recorded practice through the copy and compared its commands with what the
  robot logged, cycle by cycle, tens of thousands of times. This turned
  "it should match" into evidence.
- **A pure simulation with no screen.** Everything under the simulation knows
  only numbers: drills, trackers, models. Renderers receive a snapshot of the
  world and draw it. That made every drill testable with plain numbers and let
  us add a 3D view later without touching a drill.
- **Meters inside, feet outside.** All math runs in metric, the robot's own
  frame (forward is downfield, left is positive, counterclockwise is
  positive). Every number a driver reads is feet or inches, because the
  curriculum is written that way. A single conversion layer is the only place
  the two meet.
- **Replaceable pieces behind interfaces.** The robot model and the renderer
  are interfaces. The first robot model is simple; a physics-engine version
  can replace it later, and the 3D view replaced the 2D one as the default,
  with neither change touching the drills.
- **Ground realism in the robot's logs.** After a practice day, we fit the
  robot model to the recorded logs: how fast it reaches speed, how far it
  slides, how fast it spins. A model that looked right by eye was off on all
  three. The defaults now come from a measurement, and a test pins them.
- **Port the shot solver the same way.** The shot aiming copies the robot's
  own solver, with its tables, latency and filters, and tests run a recorded
  match's worth of loops through it. The flight of the piece is the sim's own
  physics, and the solver is never adjusted to make the piece land. If the
  robot's solver misses moving shots, the sim should too, because that is
  a finding for the robot code.
- **The ghost is the same sim with a computer on the sticks.** It owns its own
  copy of the world and passes through the same drive steps, model, walls and
  ramps. This is what makes a goal built from it honest.
- **Server scores, client reports.** The trainer sends only split times and hit
  times; the server computes the score, checks the timing and the drill's
  physical limits, and ignores any score the client claims. The scoring rule
  lives in one place on each side with a test that pins them to each other.
- **Computer robots read the past, not the present.** A defender or a cycling
  partner sees the world a short reaction delay late and keeps a gap, so it can
  be fooled and cannot deadlock. A bench that runs hundreds of simulated
  matches checks it.
- **Tiers from real match data.** The pace of Poor to Elite robots was fit to
  the field system's public results and to video of top alliances, not guessed.

## What "offline single file" means

The build produces one page with every script and style inside it. Open it by
double-clicking on a laptop, no server and no wifi needed, and the controller
still works. What it leaves out are the big optional assets, like the field's 3D
structure file, which sit beside the page and which a file opened from disk
cannot fetch; the page shows the flat field image instead. Saved runs hide
themselves, since there is nowhere to send them. The rule: every feature must
work from the page's own files, and the network features must degrade to
"not shown", never "broken".

## Lessons

- **We tried to match the feel by eye and it was off.** A practice log showed
  the model accelerated too fast, slid too short, and turned too slowly. Fit
  numbers to logs, then pin them with a test, and re-fit when the robot's gains
  change.
- **The sim was "more faithful than the robot" once.** A stick's real travel is
  a rounded square, so the robot's cutoff tripped early on diagonals. The sim
  copied it exactly and a driver complained. The fix was a calibration aid on
  the sim side, then the same idea went back into the robot code.
- **A missing step hid in plain sight.** The robot scales all four wheel speeds
  together when any would exceed the top wheel speed. Leaving it out made the
  sim turn faster than the robot while moving. We found it by replaying a log
  with and without the step.
- **An identical defender taught memorizing.** An early
  defender was the same every time, so practice taught memorizing. Randomized
  bite-or-stay-home choices and reaction delays fixed it.
- **Self-pinning looked like a win and was not.** In defense, a computer
  defender that pinned the player by cornering itself counted as a foul on the
  player. A "no giveaway" rule fixed it.
- **A tier table from one season did not fit this season's rules.** The pace of
  a typical robot did not account for this season's alternating scoring windows,
  and the match drill was wrong until the computer robots planned around them.
- **Ranking needs rules that survive cheating.** The server must time the run
  itself, check the splits against what a robot can physically do, and decide
  the score. Trusting the client's number would have ruined every board.
- **Say what is not measured.** The wall bounce and ramp flight have no log to
  check against. Writing that in the docs is better than pretending.
- **Free hosting has a budget.** Polling and background timers use a shared
  quota. The trainer is static for this reason, with no server of its own.

## Related

- [features/README.md](features/README.md)
- `../shared/documentation-habits.md`
- `../shared/how-we-work-with-ai.md`
