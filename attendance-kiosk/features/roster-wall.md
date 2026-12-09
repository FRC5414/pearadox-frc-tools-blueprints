# The wall of who is here right now

**Who uses it:** students / mentors / anyone watching the shared screen
**Part of:** Attendance Kiosk
**Builds on:** [scan-in-and-out.md](scan-in-and-out.md)

## Why it exists

A sign-in box alone does not answer the question everyone actually asks
while standing in the shop: "who else is here right now?" A team's previous
system showed this as a plain photo grid that only refreshed when the
screen unlocked, so two kiosks in different rooms could disagree with each
other. This feature is a live, always-updating wall of everyone with an
open visit, split so mentors are easy to find in a room mostly full of
students, and readable at a glance by whoever glances over from across the
room.

## What it does

- Shows two panels: a tall one for students, a short one for mentors and
  teachers, each showing only people who are currently signed in. A tile
  disappears the moment that person signs out.
- Each tile shows a small photo when the person has one on file, and falls
  back to their initials in a colored circle when they do not (including
  when a photo briefly fails to load).
- Names on the wall are shortened to a first initial and last name (never
  the full name), since this screen is visible to the whole room and to
  anyone who walks by it.
- A search box filters both panels at once, by first name, last name, or ID
  number, useful for a mentor walking the room with a phone checking that
  everyone present is actually signed in.
- A sort button cycles the order between arrival order (the default),
  first name, and last name.
- While any mentoring session is running, a "Mentoring first" switch groups
  currently mentoring people above everyone else in both panels, with the
  sort above still ordering each group. It does nothing when no session is
  running and starts off.
- The newest arrival is kept scrolled into view automatically, as long as
  nobody is searching or sorting by name.
- The student panel's header also shows a small warning count when one or
  more present students still owe a safety requirement (see
  [wall-alerts.md](wall-alerts.md)), so a coach can decide to run it that
  day.
- The screen checks for updates on its own on a schedule: quickly while
  people are actively arriving or leaving, more slowly when the room has
  been empty for a while, and not at all while the browser tab is not
  visible. An open wall also reloads itself when a new version of the app
  is released, but only when nobody is mid-scan, so a screen left up all
  week stays current. See [how-we-built-it.md](../how-we-built-it.md) for why that
  matters on a low-cost hosting plan.

## How it flows

1. Someone signs in at the scan box (a separate feature); within moments,
   their tile appears on the wall, in the Students or the Mentors panel
   depending on who they are.
2. Anyone looking at the wall, or at a second device (a mentor's phone,
   say) showing the same screen, sees the same tile appear, since both
   devices are reading the same live list.
3. A person on the wall stays there until they sign out (or a staff member
   signs them out for them, a separate feature), at which point their tile
   disappears from every device showing the wall.
4. Typing into the search box narrows both panels to matching people
   without sending any extra request: it filters the list that is already
   on screen.

## Rules and edge cases

- **Names are shortened everywhere on this screen, on purpose.** This is a
  shared, always-visible screen, so full names are deliberately withheld
  even though the system knows them. A team building this should treat
  "what the wall displays" and "what the system stores" as two different
  levels of detail.
- **The search box can match on someone's first name even though the tile
  never displays it.** The system quietly includes a lowercase, non-visible
  first-name value in what a signed-in kiosk screen receives, specifically
  to make search possible, and never renders it directly. That is a
  deliberate, narrow exception to the "shorten everything shown" rule, not
  a reversal of it.
- **Nobody who is not currently signed in appears here at all, searchable
  or not.** A search with zero results simply means "not currently present,"
  which answers a walk-around headcount question without needing a second,
  larger list of the whole roster.
- **Tiles never link anywhere.** Tapping a name does not open a profile or
  any personal page, because this screen can be seen by the whole room.
  (Tapping a tile does trigger a staff action, covered in
  [staff-tools-on-the-wall.md](staff-tools-on-the-wall.md), but it never
  navigates anywhere.)
- A person with no name on file yet (see
  [matching-people-to-badges.md](matching-people-to-badges.md)) still shows
  up on the wall, labeled by their raw ID number until an admin gives them
  a name.

## What it needs to remember

The wall does not store anything of its own: it is a live view over the
same visit records the sign-in screen writes, plus a small amount of
information about each known person (their display name, whether they are
staff or a student, and an approved photo if one exists).

## What the screen looks like

Two sentences: the wall is the left, larger side of the kiosk screen, a
search-and-sort bar sitting above two scrollable panels of small tiles.

```
+--------------------------------------------------+
| [ Search name or ID.......... ]   [ Sort: Arrival]|
+--------------------------------------------------+
| STUDENTS (12)              "2 need safety test"   |
| [pic] [pic] [pic] [pic] [pic] [pic]  ...          |
+--------------------------------------------------+
| TEACHERS / MENTORS (2)                            |
| [pic] [pic]                                       |
+--------------------------------------------------+
```

## How to check it works

- [ ] Sign someone in: their tile appears on the wall within moments, in
      the correct panel.
- [ ] Sign that same person out: their tile disappears from the wall on
      every device showing it, not just the one used to sign out.
- [ ] Type part of a signed-in person's first or last name into search: the
      matching tile stays visible and non-matching tiles hide.
- [ ] Search for a name that belongs to someone NOT currently signed in
      (even if they are a known member): the search shows no results,
      since the wall only ever lists people currently present.
- [ ] While a mentoring session runs anywhere, turn on "Mentoring first":
      mentoring people move to the top of each panel and the sort still
      applies inside each group.
- [ ] Cover the tile's photo path with a broken link (or wait for one to
      expire): the tile falls back to initials instead of a broken image.

## Related

- [scan-in-and-out.md](scan-in-and-out.md): what puts someone on this wall
  in the first place
- [matching-people-to-badges.md](matching-people-to-badges.md): where the
  name and photo on a tile come from
- [wall-alerts.md](wall-alerts.md): the warning rings and badges tiles can
  carry
- [staff-tools-on-the-wall.md](staff-tools-on-the-wall.md): what happens
  when a staff member taps a tile
