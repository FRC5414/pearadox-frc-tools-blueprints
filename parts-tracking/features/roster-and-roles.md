# The roster page and sub-roles

**Who uses it:** staff manage it; every member's own grants affect only them
**Part of:** Parts Tracker
**Builds on:** nothing

## Why it exists

Any team member can submit a part, and that low barrier is the point. But
letting anyone move a part through the shop floor, or edit any part at all,
would make the status board impossible to trust. Three extra, narrow roles,
layered on top of whatever staff-versus-member distinction the wider team
system already tracks, solve exactly that: a Fabricator role that can run
the shop queue, a Designer role that can edit or cancel any part, and a
Design lead role that manages the subsystem and robot-build lists, without
any of them becoming a full staff permission.

## What it does

- A staff-only roster page lists every team member and shows a toggle for
  each of the three extra roles.
- Turning on Fabricator immediately lets that person start, finish, skip,
  and reopen shop steps on any part.
- Turning on Designer immediately lets that person edit or cancel any part,
  not just parts they personally submitted or are listed on, but does NOT
  let them move a part's steps forward; those are separate powers.
- Turning on Design lead opens the subsystems page (add, rename, archive,
  link a design document, run the CAD audit) and nothing more.
- Any mix of the three roles can be held at once, or none; holding one
  implies nothing about the others.
- The roster list can be searched by name.
- A member who has missed a required team-wide deadline is hidden from the
  everyday roster view by default, with a toggle to show them anyway, the
  same rule the rest of the team's tools follow.

## How it flows

1. A staff member opens the roster page.
2. They find a member, by scrolling or searching, and flip on Fabricator,
   Designer, Design lead, or any mix.
3. The change takes effect immediately: the next time that member opens the
   app, their new abilities are already active, with nothing to sign out
   and back in for.

## Rules and edge cases

- These three roles are additive on top of the team-wide member-versus-staff
  distinction the whole team system already provides; they are NOT a
  replacement for it, and this page cannot grant or remove staff-level
  access.
- Anyone can already submit a part with no role at all; these roles only
  affect who can act on OTHER people's parts, or move steps forward, which
  is the trust boundary that actually mattered in the old workflow's
  breakdowns.
- The Designer role is a genuinely different power than the ability to move
  steps forward: a team building this should resist merging the two just
  because they sound related, since a design-focused student and a
  machine-running student are not always the same person.
- A member who is automatically hidden for missing a deadline still keeps
  whatever role grants they already had; hiding them from the everyday list
  is a visibility choice, not a revocation, and a toggle un-hides them
  without changing anything about their access.

## What it needs to remember

For each team member, which of the Fabricator, Designer and Design lead
roles they currently hold, if any. Nothing else here is unique to this
feature; who is staff, and who is a current member in good standing, is
read from the team's existing shared account system.

## What the screen looks like

```
+--------------------------------------------------+
| Roster                          Search: [______]  |
+--------------------------------------------------+
| Name     Designer  Fabricator  Design lead        |
| Ada L.     [x]        [x]          [ ]             |
| N. Tesla   [ ]        [x]          [x]             |
+--------------------------------------------------+
| [ ] Show members who missed a deadline             |
+--------------------------------------------------+
```

## How to check it works

- [ ] Turning on Fabricator for a member lets them start and finish a step
      on a part they had nothing to do with.
- [ ] Turning on Designer for a member lets them edit and cancel a part
      they did not submit and are not listed on, but they still cannot
      start or finish a step.
- [ ] Turning on Design lead for a member opens the subsystems page for
      them, and they still cannot edit another person's part.
- [ ] A plain member cannot open this page at all.
- [ ] A member who missed a deadline is hidden by default and appears once
      the "show" toggle is switched on.

## Related

- [edit-routing.md](edit-routing.md)
- [run-operations.md](run-operations.md)
- [../roles-and-access.md](../roles-and-access.md)
