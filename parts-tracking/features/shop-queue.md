# The shop queue by machine

**Who uses it:** everyone views it; the fabricator role and staff act on it
**Part of:** Parts Tracker
**Builds on:** [submit-a-part.md](submit-a-part.md)

## Why it exists

The old chat-based request list was one long thread with no way to see, at a
glance, what the router still needed to cut versus what was waiting on the
mill. This feature is a live queue that is automatically sliced by machine,
so whoever is standing at a given machine sees only the parts that are
actually theirs to run next.

## What it does

- Shows every active part in a compact table (good for scanning many parts
  at once) or a card layout (good on a touchscreen or a phone); either view
  can be picked at any time.
- Tabs split the queue by machine or step type (router, mill, lathe, 3D
  print, deburr, powder coat, and so on); a part appears under a tab only
  while that step is the one it is waiting on or working through.
- Parts that share the same material, thickness, and cutting tool can be
  grouped into "runs," so a fabricator can see everything that could
  reasonably be cut in one setup.
- Every part shows a step strip: its whole planned routing, with the current
  step visually marked, so it is obvious what is done, what is next, and
  what is left.
- From the table, the current step can be started or finished with one tap,
  without opening the part's own page.
- Filters (status, subsystem, robot, material, search text) narrow the list,
  and the chosen filters and view stay in the page's address, so a bookmark
  or a refresh keeps them.
- Parts checked for cutting problems (see the drawing-check feature) show a
  small warning marker right in the queue, with no extra clicks.
- Superseded parts (an older batch replaced by a re-cut) are hidden from the
  queue by default.

## How it flows

1. A fabricator opens the queue and picks the tab for the machine they are
   standing at.
2. They see every part waiting on or currently in that step, grouped into
   runs where the material and tool match.
3. They tap Start on the step they are about to run, then Finish when the
   piece is done; the part's overall status updates itself.
4. If a part needs a step out of order, that is possible too, with a short
   required note explaining why.
5. Anyone without permission to run the shop floor still sees the whole
   queue, just without the Start and Finish buttons.

## Rules and edge cases

- A part shows up under a machine's tab only while a step for that machine
  is next in line; once that step finishes, the part moves to whichever
  machine's tab is next, automatically, with no separate move step.
- Grouping into a "run" is by material, thickness, AND required cutting tool
  together: two parts in the same material and thickness but needing
  different tools are not the same run, because in a shop that keeps one
  tool loaded at a time, that really is two separate setups.
- A part with no cutting-check on file yet groups last, under its own "tool
  not known yet" bucket, rather than being silently lumped in with parts
  that might not share its needs.
- Running a step out of its normal order (finishing step three before step
  two, say) is allowed, since shop reality does not always match the
  planned order, but it requires a short note so the "why" stays on the
  record.
- The queue's own filter controls have to keep working on a narrow phone
  screen without letting the page itself scroll sideways; a wide table can
  scroll inside its own box instead.

## What it needs to remember

Nothing beyond the part record and its routing (see
[../data-model.md](../data-model.md)); the queue is a live view built from
each part's current step and its cutting-check summary, not a separate
memory of its own.

## What the screen looks like

```
+--------------------------------------------------+
| Parts queue                [Table] [Cards] [+New] |
+--------------------------------------------------+
| Router | Mill | Lathe | 3D Print | Deburr | Coat  |
+--------------------------------------------------+
| Run: 0.25in 6061 AL, 1/8in bit (3 parts)          |
|  Part name       Step strip        [Start][Finish]|
|  Part name       Step strip        [Start][Finish]|
+--------------------------------------------------+
| Filters: Status v  Subsystem v  Search...          |
+--------------------------------------------------+
```

## How to check it works

- [ ] Finishing a step on one part moves it out of that machine's tab, and
      it appears under the next step's tab.
- [ ] Two parts with identical material and thickness but different
      required tools do NOT group into the same run.
- [ ] Switching to Cards and back to Table keeps the same filters applied.
- [ ] A team member with no fabricator role sees the queue and the step
      strip but sees no Start or Finish buttons.
- [ ] A part marked superseded by a re-cut does NOT appear in the default
      queue view.

## Related

- [submit-a-part.md](submit-a-part.md)
- [run-operations.md](run-operations.md)
- [edit-routing.md](edit-routing.md)
- [dxf-spot-checks.md](dxf-spot-checks.md)
