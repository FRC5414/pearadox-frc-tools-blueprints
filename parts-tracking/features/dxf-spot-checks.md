# Drawing spot checks

**Who uses it:** everyone who uploads or views a drawing file
**Part of:** Parts Tracker
**Builds on:** [submit-a-part.md](submit-a-part.md)

## Why it exists

A shop's most expensive mistake is running the wrong tool: drilling a hole
meant to be tapped for a screw thread with the wrong size bit ruins the
part, and this team had scrapped real parts exactly that way. This feature
reads a submitted drawing file the moment it is picked, and again on demand
from the part's own page, and reports what a person would otherwise only
discover standing at the machine. Every finding is advisory: nothing here
ever blocks a submission or a cut, because the person at the machine keeps
final judgment.

## What it does

- Reads the actual geometry inside an uploaded drawing file, not just its
  picture, and reports which cutting tool the part needs, in plain shop
  language.
- Puts a "which drill or tap" call-out front and center: any hole sized for
  a screw thread is named and counted by itself, because milling one open
  with the wrong tool ruins it.
- Flags a longer list of other things worth a second look: a hole too small
  for any available tool, a corner too tight for any tool to reach, a
  drawing that does not form a closed shape, more than one separate outline
  in one file, duplicated or zero-length lines left over from copying and
  pasting in the design software, material left too thin between a hole and
  an edge, a part too big for the cutting bed, and a few more, each with its
  own short plain-language reason.
- Runs automatically the moment a drawing file is picked on the submit form,
  before the part even exists, and again on demand from a "Check drawing"
  button on the part's own page.
- The result is cached on the part so it shows immediately with no waiting,
  but pressing the check button always re-reads the actual file rather than
  trusting the cached copy.
- The queue shows a small warning marker on any part with a finding, with no
  need to open it.
- Any hole sized for a screw thread gets a visible ring drawn right on the
  drawing preview, so it is obvious which holes those are.

## How it flows

1. A drawing file is picked (submit form) or a "Check drawing" button is
   pressed (part page).
2. The file is read and its geometry is measured: outlines, holes, corners,
   and the material left between features.
3. A short "tool call" appears first: which cutting tool the part needs, and
   which holes are meant to be drilled or tapped rather than milled.
4. Below it, a longer list of anything else worth a second look, each with a
   plain-language reason.
5. Nothing here stops the submission or blocks a cut; it is information for
   whoever runs the part.

## Rules and edge cases

- This never blocks anything. Every finding is advisory, always, by design;
  a shop team's own judgment always wins.
- A drawing file does not always record its own units, so when the file is
  silent, a physical plausibility guess is used (a hole size that only makes
  sense as inches versus one that only makes sense as millimeters); this is
  a stated exception, not a hidden assumption.
- A rounded corner that faces INTO the material (an outside corner the tool
  simply drives around) is not the same problem as one that faces a pocket
  the tool has to fit inside; only the second kind actually limits which
  tool can be used. Treating both the same produces constant false alarms.
- Some checks compare a hole not just to the edge of the part but to its
  neighboring holes too, since a thin sliver between two features is just
  as fragile as a thin sliver at the edge.
- Every rule has a stable identifying name so a team can track which
  specific findings appear on a part over time, and every finding carries a
  severity: some mean "this will not work," others mean "worth confirming."
- Whenever the underlying rules change in a way that would make an older
  cached result misleading, the cached copy is marked as checked by an
  outdated ruleset instead of shown as current, and it refreshes the next
  time the file is touched.
- **One numeric threshold here is a guess, not a confirmed shop number: how
  much material must be left between a hole and the nearest edge or
  neighboring hole.** It is set at roughly 0.06 inches (about 1.5
  millimeters), chosen by working backward from one real accepted part
  rather than from a stated shop rule, specifically so it would not fire
  false alarms on parts the shop was already happy with. Replace it with a
  real number once the shop has one, and expect to tune it again.
- The list of known tool sizes, drill and tap sizes, and stocked bore sizes
  is a small, editable list of shop facts, not a live inventory system; keep
  it current by hand as the shop's tooling changes.

## What it needs to remember

For each part, the most recent drawing-check result (which tool it needs,
its holes and their likely purpose, and every other finding with its
severity), which ruleset version produced it, and when.

## What the screen looks like

```
+--------------------------------------------------+
| Drawing check                                     |
+--------------------------------------------------+
| Tool needed: 5mm end mill                          |
| Tap size, do not mill: qty 6 @ 10-32 tap           |
+--------------------------------------------------+
| ! Two holes are within 0.01in of each other        |
| ! Material between a hole and the edge is thin     |
| [ Show measurements ]                              |
+--------------------------------------------------+
```

## How to check it works

- [ ] Uploading a drawing with a screw-thread-sized hole shows the tap
      call-out and rings that hole in the preview.
- [ ] Uploading a drawing with a hole too small for any available tool shows
      an error-level finding, not just a warning.
- [ ] Pressing "Check drawing" on an unchanged file returns the same result
      as the cached one; on a changed drawing it returns a new one.
- [ ] No finding, of any severity, blocks the submission or prevents the
      drawing from being attached.

## Related

- [submit-a-part.md](submit-a-part.md)
- [shop-queue.md](shop-queue.md)
- [onshape-drawings-audit.md](onshape-drawings-audit.md)
