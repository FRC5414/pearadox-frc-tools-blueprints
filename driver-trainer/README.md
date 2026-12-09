# Driver Trainer

A browser driving simulator for the team's driver training: a swerve robot on
the field, driven with a game controller through the same stick handling as
the competition robot, with the curriculum's drills laid out and counted
automatically.

[![The field in the driver's eye view with a robot, cones, a ghost robot, and the side panel](previews/01-field-and-panel.png)](previews/01-field-and-panel.png)

*The trainer mid-drill: the robot and its ghost on a shuttle run, hit counts
and timer over the field, the drill panel on the right. Mockup with invented
data; [more screens](#what-it-looks-like) below.*

## The problem it solved

Driver practice meant the real robot, which is busy, breakable, and shared by
a whole team. A new driver might get a few minutes a week. The curriculum's
drills needed cones, a stopwatch, and a coach counting hits by eye, and nobody
could say whether a driver was improving. The trainer lets a student practice
the same drills at home or in the lab with a gamepad, counts every cone hit and
lap, and, if the student chooses, keeps their best runs so a mentor can see who
is practicing.

## Who uses it

- **Students (drivers)**: practice drills, race the ghost, climb the ladder of
  drills, and save timed runs.
- **Coaches and mentors**: set a timed length, a speed limit, or a layout, run
  drills with a driver, and read the score boards.
- **Anyone, signed out**: every drill works with no account.
- **Teachers and parents**: no special view; parents are not part of the trainer.

## What it does

- **Drives like the robot**: a copy of the robot's stick handling, the same
  four speed percentages, stick calibration. See
  [features/drive-like-the-robot.md](features/drive-like-the-robot.md).
- **A fitted robot model**: lag, grip, walls, ramps, and the robot's CAD model.
- **Fields and views**: several seasons' fields, a 3D driver's eye view from the
  station, and a top-down view.
- **The curriculum drills**: free drive, shuttle runs, circles, figure 8s,
  S-curve routes, with cones or tape, counted automatically.
- **Timed runs and a run log**, exportable to a spreadsheet.
- **A ghost** that races the driver, and a goal set from its pace.
- **Defense, cycles, and match drills**: a reacting defender or attacker, a
  collect and score loop with the robot's own shot aiming, and a full match
  among computer robots at different skill tiers.
- **Custom layouts** that can be saved and shared.
- **Saved runs and score boards**: optional sign-in; the server scores each
  run; students see their top three, mentors see a ranked board.
- **A build-up ladder** that opens drills for students one step at a time.
- **An offline single-file build** for places with no network.

The `features/README.md` file lists every feature file, marked core or nice to
have.

## What it looks like

These are illustrative mockups built with invented data, not screenshots of the
live tool. [previews/](previews/) holds every image and the HTML page each one
was rendered from, which you can open in a browser.

| [![Run results](previews/02-run-results.png)](previews/02-run-results.png) | [![Saved runs and the ladder](previews/03-saved-runs-ladder.png)](previews/03-saved-runs-ladder.png) |
|---|---|
| **Run results.** The results of a timed run, the Goal row, the ghost's counts and the run log. | **Saved runs and the ladder.** A signed-in student's panel: saving on, a top three, and later drills still locked. |
| [![Score board](previews/04-score-board.png)](previews/04-score-board.png) | |
| **Score board.** A mentor's ranked board for one drill, with sort choices and a driver's runs. | |

<p align="center"><a href="previews/05-trainer-phone.png"><img src="previews/05-trainer-phone.png" alt="The trainer panel on a phone" width="200"></a><br><em>On a phone the field shrinks to the top and the panel stacks below.</em></p>

## A driver in the life

A student signs in, turns on saving, and sees only the shuttle drill open. She
sets a two minute timed run, watches the ghost preview the line, and drives.
The page counts legs and cone hits; at zero it says "Saved: score 31.4". The
next day she beats it, then clears the bar for circles and sees the next drill
open. A mentor opens the board and sees who has been practicing.

## Design decisions that matter

- **Copy the robot's drive code, do not design it.** Feel is the whole point.
  The copy is checked against the robot's own recorded logs.
- **The ghost is the same simulation with a computer on the sticks.** So a goal
  built from it is honest.
- **The server scores, the client reports.** A saved run is only splits and hits.
- **Practice is private by default.** Nothing leaves the browser until the
  driver turns saving on.
- **The simulation knows nothing about the screen.** It is pure numbers, so it
  is testable and the views can be swapped.
- **A nudge, not a wall.** The ladder guides students and never traps them.

See [how-we-built-it.md](how-we-built-it.md).

## How it fits with the other tools

Sign-in and the roster come from the portal; the trainer is a static site that
calls the portal only to save and read runs. The portal also shows the student
page and the mentor board. Standalone notes:
[shared/building-one-tool-standalone.md](../shared/building-one-tool-standalone.md).

## What is in this folder

1. This file, then [START-PROMPT.md](START-PROMPT.md).
2. [roles-and-access.md](roles-and-access.md) and [data-model.md](data-model.md).
3. [features/README.md](features/README.md), then one feature at a time:
   driving, drills, timed runs first.
4. [how-we-built-it.md](how-we-built-it.md) and
   [limitations-and-backlog.md](limitations-and-backlog.md).
5. [previews/](previews/): every mockup as an HTML page you can open in a
   browser, plus its PNG render, all invented data.

## If you only want the idea

A pad, the robot's own stick steps, a field with cones, and a counter. Build
that and a driver can practice at home. The ghost, the match, and the score
boards are what a season of use asked for.
