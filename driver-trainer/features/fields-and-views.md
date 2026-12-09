# Fields and views

**Who uses it:** drivers, coaches
**Part of:** Driver Trainer
**Builds on:** nothing

## Why it exists

A driver does not see the field from above. They see it through the driver
station glass, far away, at an angle. A top-down game teaches the wrong
judgment of distance. The trainer shows the field the way a driver sees it,
and keeps a top-down view for building layouts.

## What it does

- Offers a field picker with plain carpet and several past and current seasons,
  each with its real size, markings, and solid shapes. The current season's
  field also has a full 3D model of its structures.
- Shows a 3D driver's eye view: the camera sits at the driver station, about
  head height, never moves, and looks down the field. Forward is away from you.
- Turns the camera's head toward the robot, like a driver, and springs back.
- Scales everything to true life size for the screen, so a three foot robot
  covers the angle it does from the driver station. A field of view setting
  and a "Lifelike size" option adjust this.
- Shows a top-down 2D view for placing markers, as a fallback if the browser
  cannot draw 3D, and as an optional small overhead map in the corner.
- Lets the driver pick which of the three driver stations they stand at.
- Shows the drill name, timer, and counts large at the top of the field so they
  can be read from across a room.
- Lets the driver hide the hints (the "Next" line and the glowing next target)
  to drive from memory.
- Can hide the whole side panel with one key.

## How it flows

1. The driver chooses a field and a drill.
2. The drill's markers appear and the robot moves to the start.
3. The 3D camera frames the field from the chosen station.
4. Switching views never resets the robot, the drill, or the timer.

## Rules and edge cases

- **Everything is feet and inches on screen.** The curriculum is written in
  feet. Inside, math runs in meters and radians (see
  [../how-we-built-it.md](../how-we-built-it.md)).
- **Blue alliance side is the near wall.** Each season's markings are drawn on
  the floor image so a drill laid out on a real route looks right.
- **The 3D structures are a separate file.** The offline single-file build
  leaves them out and shows the flat floor image instead; the tool works
  fully either way.
- Hiding the panel hides the saving chip too, but the "saving as" label stays
  on the field so nobody forgets they are being recorded.
- The field models come from a public asset collection under an open license,
  and the license text is kept beside the model.

## What it needs to remember

The chosen field, view, station, field of view, and toggles live in the
browser. Each season's field data (size, markings, solid shapes, driver
stations) is fixed data in the app.

## What the screen looks like

The 3D view fills the page with a side panel on the right.

```
+-------------------------------------------+----------------+
| Shuttle runs        12 legs   1:14        | Field: [2026]  |
|                                           | Drill: [...]   |
|          far wall, field in perspective   | Saved runs     |
|        o            o         o           | Timer / results|
|            (robot)                        | Run log        |
|  [overhead map]                           | Speed limits   |
+-------------------------------------------+----------------+
```

## How to check it works

- [ ] The field looks right from each of the three stations.
- [ ] Switching to 2D and back keeps the timer running.
- [ ] Pressing the panel key hides and shows the panel.
- [ ] With hints off, the Next line and glow disappear but counts still work.
- [ ] On a browser without 3D, the 2D view is shown with a short message.

## Related

- [curriculum-drills.md](curriculum-drills.md)
- [custom-layouts.md](custom-layouts.md)
- [offline-build.md](offline-build.md)
