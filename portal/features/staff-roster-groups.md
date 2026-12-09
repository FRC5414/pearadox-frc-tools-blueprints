# Roster groups

**Who uses it:** staff who can see the student roster
**Part of:** Team Portal
**Builds on:** accounts-roles-and-permissions.md

## Why it exists

Mentors kept asking for the attendance of a specific set of students: the student leaders, the drive team, the pit crew. Finding each by name every time was slow. A roster group is a named, shared set of students that staff build once and then filter the roster by.

## What it does

- The roster's filter row gains a group picker: "All students" or one group, each showing how many of its students are on the roster being viewed.
- Picking a group shows only those students, combined with the existing search, school, first-year versus veteran and deadline filters. The hours columns give the attendance picture the leaders needed.
- **New group** and **Edit group** open a panel with a name box and a tick box in front of every student, plus Tick all shown, Untick all shown, Show ticked only, Save, Cancel and Delete (with a confirm).
- While editing, the group filter steps aside so every student is available to tick. Saving selects the saved group.

## How it flows

1. A staff member opens the roster and presses New group.
2. They search or filter, tick all shown, and fine tune.
3. They name and save it; the roster now filters to that group.
4. Anyone with roster access can later edit or delete it.

## Rules and edge cases

- **A member is a student number, not one season's roster row.** Rosters are created per season, but the number stays the same year to year. So a group carries into the next season, and also filters a past season's roster. Graduated leaders simply stop appearing, and the edit panel says how many ticked students are not on the roster being viewed.
- **Groups are shared.** Everyone with roster access sees and changes the same groups. They are a convenience label, not a permission and not a status, and nothing outside the roster page reads them.
- **Students and parents never see groups.**
- **Names are 1 to 40 characters and unique ignoring case.**
- **Saves replace by difference:** only added and removed members are written, so two staff editing at once do not wipe each other's ticks.
- **Fail soft** before the database additions exist: the picker is hidden rather than erroring.
- Demo mode masks the group member names like any other roster data.

## What it needs to remember

A group has a name and who created it. A group has members, each a student number with who added it and when.

## What the screen looks like

```
+------------------------------------------------------------+
| Students   Group: [Leaders (9) v] [New group] [Edit group]  |
+------------------------------------------------------------+
| Editing "Leaders"   Name: [Leaders____]  [Tick all 62 shown] |
|  [x] Ada Lovelace     [ ] Grace Hopper    [x] ...            |
|                              [Save] [Cancel] [Delete]        |
+------------------------------------------------------------+
```

## How to check it works

- [ ] Make a group of three students and confirm the picker shows 3 and filters to them.
- [ ] Search for a name while editing and use Tick all shown to add a batch.
- [ ] Switch to a past season's roster and confirm the group still filters it.
- [ ] Negative check: a staff member without roster access sees no group picker, and a student cannot reach any of it.

## Related

- attendance-records-and-views.md: the hours columns the group is used to read.
