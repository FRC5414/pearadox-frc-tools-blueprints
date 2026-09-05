# Robot Museum

**Who uses it:** students, mentors, admins (any signed-in team member browses; editors and staff write)
**Part of:** The Pearadoc
**Builds on:** nothing

## Why it exists

A team builds a new robot every season, and a few years later nobody
remembers which folder holds the code, which season's CAD actually still
opens, or whether that robot even still runs. This section is a simple,
permanent catalog of every robot the team has built.

## What it does

- Lists every robot with its build year and current condition: functional,
  semi-functional, not functional, decommissioned, or unknown.
- Flags a robot as "demo-ready" if it can still be pulled out for a school
  visit or an open house.
- Links out to photos, a reveal video, that season's code, and CAD files,
  whichever of those exist for it.
- Editors add and edit robots; anyone signed in can browse.

## How it flows

1. A member opens Robot Museum and sees every robot as a card, most recent
   build year first.
2. They click a link chip (Photos, Reveal video, Code, CAD) to open that
   resource in a new tab.
3. If a link is wrong or a robot's condition needs updating, they tell an
   editor, who fixes it from the same card.
4. A robot missing a photo, or left at "unknown" status, shows up on the
   site's needs-attention list.

## Rules and edge cases

- Any of the four links (photos, video, code, CAD) can be left blank; only
  the ones that exist show as clickable chips.
- "Demo-ready" is separate from "functional": a robot can still run but be
  unsafe or impractical to bring somewhere.
- Deleting a robot record outright is limited to staff, since it is
  permanent team history.

## What it needs to remember

For each robot: its name, the season it was built, its current condition,
whether it can be demoed, and links to its photos, reveal video, code, and
CAD files.

## What the screen looks like

A simple grid of cards, two per row on a wide screen.

```
+--------------------------------------------------+
| Robot Museum                         [Add robot]  |
+--------------------------------------------------+
| Robot 2026     2026   [Functional][Demo-ready]    |
|   [Photos] [Reveal video] [Code] [CAD]     [Edit] |
+--------------------------------------------------+
| Robot 2025     2025   [Semi-functional]           |
+--------------------------------------------------+
```

## How to check it works

- [ ] Open Robot Museum: every robot shows with its year and condition.
- [ ] Click a "Photos" chip on a robot that has one: it opens in a new tab.
- [ ] Confirm a robot with no CAD link simply has no CAD chip, rather than
      a broken link.
- [ ] As a plain member, confirm there is no Edit button anywhere (should
      NOT be possible).

## Related

- `editing-and-maintenance.md`
- `global-search.md`
