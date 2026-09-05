# Submit a part

**Who uses it:** students, mentors, admins (any current team member in good standing)
**Part of:** Parts Tracker
**Builds on:** nothing

## Why it exists

Before this tool, part requests went through a chat channel: a designer typed
out the material, thickness, and quantity by hand, pasted a CAD link, and
attached a file, and it was easy for a detail to get lost or entered
inconsistently from request to request. This feature turns that into a form
that fills in most of itself from the same identifying name the design
software already generates, so a designer spends less time retyping specs and
every request lands with the same information every time. Cut/machined parts
and 3D-printed parts are different enough (files, guidance, planned steps)
that the form offers two variants of itself.

## What it does

- Any current team member in good standing can submit a part; nobody needs a
  special role to ask for something to be made.
- Picking a drawing file first reads its file name and, when it matches the
  design software's naming pattern, immediately fills in the robot,
  subsystem, batch version, thickness, material, quantity, and year fields.
- A "paste the part name" box does the same parsing when there is no file to
  pick yet, or when the name needs to be typed by hand.
- If neither parses (a hand-made or 3D-printed part, or a name typed a little
  wrong), every field can still be filled in manually.
- Choosing "cut or machined" versus "3D print" changes which fields and files
  the form asks for.
- A cut/machined part uploads a drawing file and a separate one-page drawing,
  plus an optional link to the full CAD assembly.
- A 3D-printed part instead requires a pasted link to the model file, a
  filament choice with a one-line note about that filament, and a
  collapsible panel of general printing guidance (wall thickness,
  orientation, tolerances).
- Picking a file opens an inline preview right there in the form, so a
  submitter can confirm they grabbed the right file before sending it.
- The material typed or parsed is checked against the team's known stock
  list; an unrecognized material never blocks the submission, it just shows
  a "did you mean...?" hint.
- Multiple designers and multiple "who receives the finished part" people can
  be tagged; the submitter defaults to being listed as a designer.
- On submit, a starting sequence of shop steps is created automatically based
  on whether the part is cut or printed (see "Edit a part's routing" for
  changing it afterward).

## How it flows

1. The user opens the submit page and chooses "Cut / machined" or "3D print."
2. Cut/machined: they pick the drawing file first; if its name matches the
   naming pattern, the form fills itself in and shows an inline preview.
   3D print: they paste a link to the model file and pick a filament.
3. Any field the parsing missed, or got wrong, is corrected by hand; a
   completely unrecognized part can be filled in entirely by hand instead.
4. The submitter adds any other designers, chooses who should receive the
   finished part, and writes any extra notes.
5. On submit, the server checks every field again, even the ones the browser
   already checked, and names exactly which field is wrong if something
   fails.
6. A new part record is created with a starting routing and appears
   immediately in the shop queue and on the submitter's own dashboard list.

## Rules and edge cases

- The identifying name is not invented by this tool: it comes from the CAD
  software's own naming convention, and the tool's job is only to read it. A
  team without that convention should let a person type a made-up
  identifier instead, and treat "does it look like a real name" as an
  optional nicety, not a requirement.
- A name that does not parse is never a hard stop. The form falls back to
  manual entry rather than rejecting the file or the paste.
- Two years of naming history can exist side by side (an older style that
  spells the year with four digits, a newer one with two); both are accepted
  and stored in a normalized form, but what the user originally typed is
  kept too, so it can be shown back to them unchanged rather than silently
  rewritten.
- A duplicate identifying name is rejected outright: the same CAD-minted name
  can only exist once, which is what catches an accidental double
  submission.
- Small drawing files are uploaded directly; the much larger 3D-print model
  files are only ever linked, never uploaded, to keep shared storage usage
  small.
- Switching from "cut/machined" to "3D print" (or back) clears any file
  already picked, so nothing gets attached to the wrong kind of part by
  accident.
- The material list is a starting point, not a wall: an unusual material
  still submits, with a gentle nudge rather than a rejection.

## What it needs to remember

For each part: its identifying name (and the pieces parsed out of it, such as
which robot, which subsystem, which batch version, thickness, material,
quantity, and year), an optional plain-language nickname, whether it is
cut/machined or 3D-printed, its material and thickness or its filament and
print notes, a link to its model or its CAD assembly, its drawing files, who
designed it, who should receive it, any extra notes, and its starting
sequence of shop steps.

## What the screen looks like

The submit form leads with the file picker and the paste box, then the
parsed fields, then people and notes, so the thing that fills the form in
comes before the form itself.

```
+--------------------------------------------------+
| Submit a part                                     |
+--------------------------------------------------+
| ( ) Cut / machined     ( ) 3D print                |
+--------------------------------------------------+
| [ Choose drawing file ]   <inline preview>         |
| Paste the part name: [______________________]     |
+--------------------------------------------------+
| Robot: [___]  Subsystem: [___]  Version: [_]       |
| Thickness: [____]  Material: [________] Qty: [__]  |
| Designers: [multi-select]  Receivers: [multi-select]|
| Notes: [______________________________]            |
+--------------------------------------------------+
|                                    [ Submit part ] |
+--------------------------------------------------+
```

## How to check it works

- [ ] Picking a correctly named drawing file fills in every parsed field
      automatically.
- [ ] Pasting a name that does not match the pattern does not fill anything
      in and does not show an error; manual entry still works afterward.
- [ ] Submitting the same identifying name twice is rejected the second time.
- [ ] Switching between "Cut / machined" and "3D print" changes which fields
      and uploads are shown.
- [ ] A required field left empty is caught by the server, not only by the
      browser (turn off client-side checks and confirm the server still
      rejects it).
- [ ] A member who has missed a required team deadline should NOT be able to
      reach the submit page at all.

## Related

- [shop-queue.md](shop-queue.md)
- [edit-routing.md](edit-routing.md)
- [run-operations.md](run-operations.md)
- [../data-model.md](../data-model.md)
