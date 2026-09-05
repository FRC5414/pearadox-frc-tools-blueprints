# Student sub-roles granted by sibling tools

**Who uses it:** students, staff (and some student leaders) inside each
sibling tool
**Part of:** Portal (the shared account); the grant screens themselves live
inside each sibling tool
**Builds on:** [accounts-roles-and-permissions.md](accounts-roles-and-permissions.md)

## Why it exists

The main portal's role system covers students, parents, and staff, but a
student's abilities inside one specific side tool (a parts-fabrication
tracker, a sponsorship tracker, a media library) need to be much more
specific than "student" or "not student": one student designs parts,
another builds them; one edits the team's history archive, another only
browses it. Building a whole separate account system per tool would be
wasteful, and cramming every tool's fine-grained student roles into the
main staff-permissions screen would clutter it with abilities a portal
admin has no reason to manage directly. Instead, each tool grants its own
student abilities from its own roster page, using the exact same
per-person permission mechanism the main portal already uses for staff.

## What it does

- Each sibling tool has its own roster (or "people") page listing team
  members who use it.
- A staff member with that tool's management ability (or, for a couple of
  broader abilities, a designated student leader) can grant a student a
  named ability specific to that tool, right from that roster page: for
  example, letting a student run parts through the shop floor, edit a
  history archive, or manage sponsorship applications.
- These abilities live on the very same shared account as the student's
  portal login and their staff-style permissions, so they follow the
  student everywhere without a second account.
- The controls for granting a tool-specific ability appear ONLY on that
  tool's own roster page, never on the main portal's staff-permissions
  screen. Handing a student the ability to do something inside one tool is
  that tool's own decision.
- A student sees their new ability take effect the next time they open that
  tool.

## How it flows

1. A staff member (or an eligible student leader) opens a sibling tool's own
   roster page.
2. They find the student and grant (or remove) one of that tool's named
   abilities.
3. The change is saved immediately against the student's shared account.
4. The student's next visit to that tool reflects the new ability right
   away; nothing needs a fresh sign-in.

## Rules and edge cases

- Every tool-specific ability belongs to exactly one tool. Using it, or
  trying to, in any other tool does nothing.
- The full catalog of every ability and sub-role label in the whole system,
  staff abilities and tool-specific student abilities alike, is defined in
  one place first (the main portal), and every tool keeps its own trimmed
  copy of just the labels it uses. A brand-new ability always gets added to
  the master list before any tool can grant it, so the same word can never
  quietly mean two different things in two different places.
- A student can hold sub-roles in several different tools at the same time
  with no conflict between them, since each is entirely independent.
- A small number of abilities are broad enough to be grantable from BOTH the
  main staff-permissions screen (by an admin) and the tool's own roster page
  (by a qualifying student leader). Most tool-specific abilities are
  deliberately left off the main staff screen entirely, so they can only
  ever be granted from the tool that actually owns them.

## What it needs to remember

For each sibling tool, which students currently hold which of that tool's
named abilities, stored alongside the rest of that student's shared
account.

## What the screen looks like

This screen lives inside each sibling tool, not the main portal itself. It's
a roster table with a role-grant control per row.

```
+--------------------------------------------------+
| [Tool] Roster                                      |
+--------------------------------------------------+
| Name              This tool's abilities            |
| A. Student        [x] Fabricator   [ ] Designer     |
| B. Student        [ ] Fabricator   [x] Designer     |
+--------------------------------------------------+
```

## How to check it works

- [ ] From a sibling tool's own roster page, grant a student one of that
      tool's abilities: the student can now do that one specific thing
      inside that tool.
- [ ] Remove the ability: the student can no longer do it.
- [ ] **Should NOT work:** an ability granted inside one tool should have no
      effect at all inside a different tool. A student granted an ability
      in the parts tool should gain nothing in the sponsorship tool.

## Related

- [accounts-roles-and-permissions.md](accounts-roles-and-permissions.md)
- [accounts-tools-page.md](accounts-tools-page.md)
