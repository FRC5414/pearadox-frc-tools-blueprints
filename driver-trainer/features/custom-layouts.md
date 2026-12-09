# Custom layouts

**Who uses it:** coaches, drivers
**Part of:** Driver Trainer
**Builds on:** [fields-and-views.md](fields-and-views.md)

## Why it exists

The curriculum's drills are fixed. A coach often wants a course of their own: a
tight slalom, a drill around the real game's obstacles, a copy of a practice
layout in the shop. A layout editor lets them place markers, save the layout,
and share it as a small file.

## What it does

- Provides a **Custom layout** entry at the end of the drill list.
- Places cones by clicking and tape by dragging a line; removes a marker with a
  right-click.
- Places a **start pose** by click or drag, with the heading from the drag.
- Lists every marker in feet in a table, where a typed number moves it exactly.
- Counts distance, average and top speed, cone hits, tape crossings, and wall
  hits.
- Saves named layouts in the browser and loads or deletes them later.
- **Exports** a layout as a small JSON file to share and **imports** one,
  with a plain message on a bad file.
- Remembers the current layout with the drill choice across reloads.

## How it flows

1. The coach picks Custom layout and presses Edit in 2D.
2. They place cones, tape and the start, and name the layout.
3. They press Drive in 3D and drive it.
4. They export the file and send it to another coach, who imports it.

## Rules and edge cases

- **Placing needs the 2D view.** The 3D view only drives.
- **Editing starts a fresh run.** The robot stays where it is but the timer
  re-arms, so a half run never mixes two layouts.
- **Anything off the field is pulled back on.** A marker dragged past a wall
  lands on the wall's edge.
- **Upper limits** on markers keep the page fast.
- **A file that is not a layout changes nothing.**
- No ghost, no goal, and no saved board for custom layouts, because no one has
  measured what a good run looks like on an invented course.

## What it needs to remember

Per layout: a name, each cone's spot, each tape line's two ends, and an
optional start pose and heading, all in feet from the near wall and right wall.

## What the screen looks like

```
+--------------------------------+
| Custom layout   [Drive in 3D]  |
| Place: (o) Cones & tape        |
|        ( ) Start pose          |
| Name [slalom]  [Save] [Clear]  |
| Saved: [slalom v] [Load][Delete]
| [Export] [Import]              |
| cone  x 12.0  y 9.0   [x]      |
+--------------------------------+
```

## How to check it works

- [ ] A cone placed by click shows in the table at the clicked spot.
- [ ] Exporting and importing a layout gives the same markers.
- [ ] Importing a random file shows a message and changes nothing.
- [ ] Editing while a run is going re-arms the timer.
- [ ] A reload keeps the layout.

## Related

- [curriculum-drills.md](curriculum-drills.md)
- [fields-and-views.md](fields-and-views.md)
