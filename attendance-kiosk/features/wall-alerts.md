# Warning rings on the wall

**Who uses it:** mentors (glancing at the wall), students (seeing their own
tile)
**Part of:** Attendance Kiosk
**Builds on:** [roster-wall.md](roster-wall.md)

## Why it exists

A team's membership system usually tracks requirements: a safety test, a
signed form, a training module, or a participation deadline. If a student
shows up and signs in normally, but is actually behind on something the
team needs from them, a mentor has no way to know just by looking at the
wall. This feature surfaces that information right on each student's tile,
so a coach can act on it that same day (run the safety test right then,
have a word with someone) instead of finding out weeks later during a
records review.

## What it does

- Puts a colored ring around a student's tile when the team's membership
  system says they still owe something: a bold color for a
  safety-related requirement, a lighter color for anything else
  outstanding.
- Adds a small number badge in the corner of the tile showing how many
  items are outstanding.
- Shows the actual list of what is owed on hover (useful on a kiosk with a
  mouse) and in the same small menu a tap already opens for other actions
  (useful on a touch screen).
- Adds up how many currently-present students still owe a safety item and
  shows that count in the Students panel header, so a coach glancing at
  the wall gets an immediate answer to "should I run the safety test
  today?" without checking each tile individually.
- Shows a separate, differently styled warning, a solid bar across the
  bottom of a tile, for a student whose team standing itself is on hold
  (for example, after missing a participation deadline), with neutral
  wording since the wall is visible to the whole room. This is a
  different situation from "owes an item" and deliberately looks
  different: it means "talk to a mentor," not "has a checklist."
- Never blocks or changes a sign-in in any way. Every one of these is
  informational only.

## How it flows

1. The team's membership system keeps track of who owes what and whose
   standing is on hold, entirely separately from this attendance tool.
2. Whenever that changes for a student, this tool's own copy of "what does
   this person owe" and "are they on hold" is quietly kept in sync,
   usually within moments.
3. The next time that student's tile is on the wall (they sign in, or the
   wall's periodic refresh runs), the ring, badge, and any hold banner
   reflect the latest information automatically.
4. A mentor glancing at the wall, or reviewing the aggregate safety count
   in the panel header, decides whether to act (run a test, have a
   conversation) right then.
5. Once the student completes whatever they owed, or their standing hold
   is lifted, the next sync clears the ring, badge, or banner
   automatically; nobody on the kiosk side has to remember to remove it.

## Rules and edge cases

- **These are warnings, never blockers.** A student who owes something can
  still sign in and out completely normally; this feature only changes
  what the tile looks like, never what a scan does.
- **A safety-related item outranks other kinds visually when both are
  true**, since it is the one a coach is most likely to want to act on
  immediately (getting someone through a required safety check before
  they use shop equipment, for example).
- **The team-standing hold banner is a different shape from the
  ring-and-badge pair on purpose**, so nobody confuses "has a couple of
  small things to finish" with "this needs a conversation with a mentor."
  Reusing the same visual for both would blur a distinction that matters.
- **If a mentoring marker (see [mentoring-toggle.md](mentoring-toggle.md))
  and a warning ring would both apply to the same tile at once, the
  mentoring marker wins the ring**, since knowing who is actively
  mentoring right now is the more time-sensitive fact in that moment; the
  warning badge still shows either way.
- **This information should fail safe, not silently disappear.** If the
  team's membership system cannot be reached for a moment, a team building
  this should decide deliberately whether tiles show no warning at all
  during that gap (fail open) rather than mistakenly showing everyone as
  behind (fail closed in the wrong direction). Showing nothing briefly is
  the safer default, since these are informational, not access controls.
- The aggregate safety count in the panel header always reflects everyone
  currently present, even while a search is narrowing which tiles are
  visible: it is meant to answer a room-wide question, not a filtered one.

## What it needs to remember

For each known person: whether they currently owe a safety-related item,
whether they owe anything else, and whether their overall standing with
the team is currently on hold. All three come from the team's membership
system and are simply mirrored here for display.

## What the screen looks like

Two sentences: a ring and small numbered badge sit on the tile itself, and
a hold banner (when it applies) sits as a solid bar across the tile's
bottom edge, always readable without needing to tap anything.

```
+------------+
|   [ pic ]  |  <- red ring: safety item owed, badge shows "1"
|  M. CURIE  |
+------------+
|  See a mentor  |  <- bottom banner: standing is on hold
+------------+
```

## How to check it works

- [ ] Mark a test student as owing a safety item in the team's membership
      system, then have them sign in: their tile should show the
      safety-colored ring and a badge of "1" within one wall refresh.
- [ ] Hover that tile (or tap it on a touch device): the specific item
      they owe should be listed.
- [ ] Clear that requirement in the membership system: the ring and badge
      should disappear from their tile on the next refresh, with no
      manual step on the kiosk side.
- [ ] Confirm a student with an outstanding item can still sign in and out
      normally, with no popup or block of any kind.
- [ ] Put a test student's standing on hold and confirm their tile shows
      the bottom banner in neutral wording, visually distinct from the
      ring-and-badge pair used for outstanding items.

## Related

- [roster-wall.md](roster-wall.md): where these rings and badges appear
- [mentoring-toggle.md](mentoring-toggle.md): the marker that outranks
  these in the ring position while it applies
- [../roles-and-access.md](../roles-and-access.md): how the team's
  membership system and this tool relate
