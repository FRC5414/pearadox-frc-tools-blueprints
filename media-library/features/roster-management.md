# Roster and access management

**Who uses it:** staff with a management grant
**Part of:** Media Library
**Builds on:** nothing (reads the team's shared roster)

## Why it exists

New members need their access turned on somehow, and doing it one click at a
time for every new student, every season, does not scale. The roster page
needed to make granting access to a whole group just as easy as granting it
to one person, since that is how it actually gets used: turning on access for
an entire incoming class at once, at the start of a season.

## What it does

- Shows the team's shared roster (the same list of members every team tool
  reads) with, for each person, toggles for the roles this tool grants:
  being able to browse the internal library at all, being able to upload,
  and being able to review and publish.
- Every toggle can be flipped for one person, or for everyone currently
  shown at once with a single "grant to everyone shown" action, which is the
  normal way this gets used.
- The list can be filtered by whether someone currently meets the team's
  standing requirements, since granting library access to someone who has
  already lost good standing has no effect (see `../roles-and-access.md`).
- For administrators, a Drive access group card (see
  `drive-access-group.md`) works out who should be in the storage drive's
  viewer group.
- People are listed by name. Someone with no name on file shows "(no name on
  file)" rather than their login, since a student's login is an ID number.
- A further section manages any shared upload-station computers (see
  `upload-station.md`): starting one, seeing which are active, and shutting
  one down early.

## How it flows

1. A staff member with the management grant opens the roster page.
2. They find the person or people they want to grant access to, or use the
   bulk action for everyone currently shown.
3. Toggling a role takes effect immediately; there is no separate save step.
4. The affected person's access reflects the change on their very next
   visit.

## Rules and edge cases

- Granting the "can review" role does not require also granting the "can
  browse the library" role by hand. Reviewing already implies being able to
  browse, since every check for library access accepts any of the stronger
  roles too.
- Staff accounts always have full access regardless of these toggles. The
  toggles exist only for granting roles to students.
- A person also automatically loses internal access the moment they fall
  out of team standing, with no toggle needed here (see
  `../roles-and-access.md`). This page's toggles and the automatic standing
  check work independently; either one alone is enough to block access.
- This is the one place in the tool allowed to change roles on the team's
  shared roster. Every other page only ever reads that shared roster; none
  of them write to it.
- Two tiers of staff exist on purpose: everyday staff (mentors and other
  adult or senior leaders) can already browse, upload, and review with no
  extra grant, but still need this page's management grant specifically to
  change other people's roles or the automatic-tagging rules. That gap
  exists so an everyday staff account cannot accidentally rewrite tagging
  rules library-wide; only someone deliberately given the stronger grant
  can.

## What it needs to remember

Nothing new. This page reads the shared account and roster records described
in `../roles-and-access.md`, and writes only the role grants on them.

## What the screen looks like

```
+--------------------------------------------------+
| Roster        Standing: [met v]   [Grant shown]   |
+--------------------------------------------------+
| Name          Library  Upload  Review              |
| A. Curie        [x]     [x]     [ ]                |
| M. Faraday      [x]     [ ]     [ ]                |
+--------------------------------------------------+
| Upload stations                    [+ Start]       |
| Media lab                Active           [End]    |
+--------------------------------------------------+
```

## How to check it works

- [ ] Grant library access to one person; they can open the internal library
      on their next visit.
- [ ] Use the bulk grant action on a filtered list; every visible person
      gets the role, and nobody hidden by the filter is affected.
- [ ] Remove someone's review role; their publish and review buttons
      disappear immediately.
- [ ] Someone without the management grant cannot open this page at all.

## Related

- `../roles-and-access.md`
- `upload-station.md`
- `review-queue.md`
- `publishing.md`
