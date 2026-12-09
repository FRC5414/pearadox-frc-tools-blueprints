# The curriculum drills

**Who uses it:** drivers, coaches
**Part of:** Driver Trainer
**Builds on:** [fields-and-views.md](fields-and-views.md)

## Why it exists

The team wrote a Driver Training Curriculum: a set of drills (shuttle runs,
circles, figure 8s, S-curve routes) that build the skills a driver needs, each
with a goal and a way to tell if it went well. On a real field, someone has to
lay out cones, time the runs with a stopwatch, and count hits by eye. The
trainer lays out the drill, counts everything automatically, and keeps the
numbers. The curriculum stays the place for each drill's teaching; the trainer
shows only the task.

## What it does

- **Free drive** for getting a feel: distance, average and top speed, wall hits.
- **Shuttle runs**: drive between two cones, vertically or horizontally. A leg
  counts when the bumper gets within a touch distance of the next cone. Tracks
  time per leg, closest approach, hits, and optionally a half turn at each end.
- **Circles**: loop around a cone or a taped circle, clockwise and
  counterclockwise, with lap times, closest gap to the cone, and an option to
  spin the robot as it goes.
- **Figure 8s**: a full loop around one cone and then the other the opposite
  way; plain circles do not count. Also counts how often the robot stopped.
- **S-curve routes**: pass gates in order out and back, mirrored if wanted,
  with correct-arrival checks that the front faces into the zone.
- Cones or tape for every drill. A cone is a hit when the bumpers overlap it;
  tape is crossed when the bumpers touch it.
- A **Placement** option puts the whole layout at the near end, middle or far
  end of the field, fitted to that season's open areas and obstacles.
- Every results panel ends with wall hits and, for the main drills, a Goal row
  (see [ghost-and-goals.md](ghost-and-goals.md)).

## How it flows

1. The driver picks a drill and its options; markers appear and the robot goes
   to the start.
2. A grey line states the task; a "Next" line and glow show the next target.
3. The first stick movement starts the timer.
4. Counts update live; hit markers flash red.
5. When the run ends it joins the run log (see
   [timed-runs-and-run-log.md](timed-runs-and-run-log.md)).

## Rules and edge cases

- **A marker counts once per visit.** A marker counts again only after the
  robot has been off it for half a second, so a bumper chattering on a cone is
  one hit, not twenty.
- **Markers are not solid.** The robot drives through them and the hit counts,
  like a flattened cone on a real floor.
- **The drill options that change distance matter.** Vertical and horizontal
  shuttles, cone and tape circles, and near or far S-curves are different
  boards for scoring because a unit means a different distance in each.
- On a season field, drills must avoid the field's own obstacles, so some
  options change: a shuttle may run under a low tunnel, a figure 8 may cross a
  ramp, and linked S-curve routes require passing under a tunnel between
  stretches.
- A wall hit counts once per crash, using the same half second rule.
- Drill options are remembered in the browser along with the chosen drill.

## What it needs to remember

For each run in progress: the drill and options, the robot's path, the counts
(legs, laps, figure 8s, cycles), splits for each unit, and every hit with its
time. Finished runs go in the run log.

## What the screen looks like

The drill card sits at the top of the side panel.

```
+--------------------------------+
| Drill: Shuttle runs            |
| Drive between the cones.       |
| [x] Show hints  Next: cone B   |
| Direction [vertical] Markers [cones]
| Touch distance [2 ft]          |
| Timer 0:41   [Start][Stop][Reset]
| Legs 18   Cone hits 0  Walls 1 |
+--------------------------------+
```

## How to check it works

- [ ] Touching a cone once, then rubbing along it, counts one hit.
- [ ] A circle drawn in the wrong direction does not count as a figure 8.
- [ ] Placing a drill at the far end moves the cones and the start together.
- [ ] Tape and cones give the same drill with different hit rules.
- [ ] Reset clears the run without changing the options.

## Related

- [ghost-and-goals.md](ghost-and-goals.md)
- [timed-runs-and-run-log.md](timed-runs-and-run-log.md)
- [custom-layouts.md](custom-layouts.md)
