# Subsystems and robot builds

**Who uses it:** everyone views them; design leads and staff manage them
**Part of:** Parts Tracker
**Builds on:** nothing

## Why it exists

Parts need to be organized by which piece of the robot they belong to (a
subsystem, like the intake or the drivetrain) and by which physical robot or
purpose they are built for (a competition robot, a practice robot, a
kit-bot, a field element, and so on). Both lists used to be fixed inside the
team's design-naming convention; letting design leads and staff maintain them here means a
new season's subsystems, or a newly needed robot-build category, do not
require a code change.

## What it does

- Design leads and staff create, rename, and archive subsystems for the current season, each
  with a short two-letter code matching what the design-naming convention
  expects.
- Parts are grouped by subsystem everywhere: the queue can be filtered by
  it, and a subsystem cannot be deleted while parts still reference it (it
  gets archived instead).
- They also maintain the list of "robot build" labels (a single letter and
  a plain-language name each, like Competition, Practice, or Field), which
  every part is tagged with; this list started as a fixed handful of
  letters and is now editable the same way subsystems are.
- Removing a robot-build label is blocked while any part still uses it, the
  same protection subsystems get.
- They can link each subsystem to its design-software document, which is
  what the CAD drawings audit reads.
- This is also where the CAD drawings audit is run, one subsystem at a time.
- The page and its navigation link are invisible to everyone else.

## How it flows

1. A design lead or staff member opens the subsystems page.
2. They add a subsystem (name plus its short code) or archive one no longer
   in use.
3. Separately on the same page, they add, rename, or archive a robot-build
   label.
4. Both lists are immediately available everywhere a part references them:
   the submit form's parsed fields, the queue's filters, and the CAD audit.

## Rules and edge cases

- The "design lead" role is deliberately narrow: it opens this page and
  nothing else. A lead cannot edit other people's parts, move a shop step,
  delete a part, override a status, hand out roles, make guest links, or
  start a shared computer session. A lead who also needs to edit other
  people's parts is given the Designer role as well.
- A subsystem or robot-build label already used by any part cannot be
  deleted outright, only archived, so history never loses its meaning out
  from under it.
- A robot-build label is just a letter code with a name attached; there is
  deliberately no strict list connecting it to anything else, so adding one
  here is cheap, but the design software's own part-naming feature has to
  be taught the same new letter too, or nobody can actually mint a part
  using it. Adding a build here is only half the job.
- A part's subsystem code has to match a real, current subsystem for the
  active season; the parsing step only checks the shape of the code, and
  the actual membership check happens when the part is created, with a
  clear error naming the real choices if it does not match.
- A subsystem's own settings (its code, whether it is archived) are
  independent of the parts that already reference it: renaming a subsystem
  does not change its parts' stored subsystem code, since that stored code
  is a point-in-time snapshot from when the part was created.

## What it needs to remember

A list of subsystems for each season (name, short code, whether it is
archived) and a list of robot-build labels (letter, plain-language name,
display order, whether it is archived), independent of the parts that
reference either.

## What the screen looks like

```
+--------------------------------------------------+
| Subsystems                          [ + Add ]     |
+--------------------------------------------------+
| Intake (IN)                 [Archive]              |
| Drivetrain (DR)              [Archive]              |
+--------------------------------------------------+
| Robot builds                        [ + Add ]     |
+--------------------------------------------------+
| C  Competition               [Archive]              |
| P  Practice                  [Archive]              |
| F  Field                     [Archive]              |
+--------------------------------------------------+
```

## How to check it works

- [ ] Adding a subsystem makes it immediately selectable from the submit
      form's parsing and its filter.
- [ ] Trying to remove a subsystem or robot-build label that still has parts
      using it is refused, and archiving it works instead.
- [ ] A plain team member, a teacher, a shared computer and a guest cannot
      reach this page's editing controls.
- [ ] A design lead can add a subsystem and link its document, but still
      cannot delete a part or edit someone else's part.
- [ ] Submitting a part with a robot-build letter that does not exist in the
      current list is rejected with a message naming the real options.

## Related

- [submit-a-part.md](submit-a-part.md)
- [onshape-drawings-audit.md](onshape-drawings-audit.md)
- [../roles-and-access.md](../roles-and-access.md)
