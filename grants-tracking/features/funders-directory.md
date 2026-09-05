# Funders directory

**Who uses it:** students, mentors, admins (everyone can view; adding a funder needs
write access; editing, archiving, or deleting one needs management access)
**Part of:** Grants Tracker
**Builds on:** nothing

## Why it exists

Before this tool, the team's list of grant sources lived in a chat channel: one row
per year, with no memory of the organization itself. A company you applied to last
year and a company you are applying to this year looked like two unrelated things,
even though it is the same relationship. This directory keeps one permanent record
per organization (a foundation, a company, a grant program, even a family that gives
directly), separate from any single year's attempt, so the relationship survives from
season to season.

## What it does

- Lists every funder the team has a relationship with: its name, what kind of funder
  it is, and how many past seasons it has an application on file for.
- Lets anyone search the list by name.
- Hides funders marked "archived" (no longer being pursued) by default, with a toggle
  to show them.
- Shows a detail page per funder: its type, how the relationship started, a website
  link, a link to where applications are submitted, free-text notes, and whether the
  funder has agreed to be named on a future public-facing page.
- Lets someone with write access add a brand-new funder from the list page.
- Lets someone with management access edit any field, archive or unarchive a funder,
  or delete one outright.
- Shows every season's application for that funder right on its detail page, so the
  whole history is one click from the organization's name.

## How it flows

1. Anyone signed in opens the funders list and sees every active (non-archived)
   funder with its type and the seasons it has been applied to.
2. A search box narrows the list by name; a toggle reveals archived funders too.
3. Someone with write access clicks "New funder," fills in a name, picks a type and
   how the relationship started, and optionally a website or application link.
4. Clicking a funder opens its detail page: contact-free background info, links, and
   every season's application for that funder, newest first.
5. Someone with management access can edit any field here, including the "may be
   named publicly" flag, or archive/delete the funder.
6. What happens next: a new funder becomes immediately available to pick when
   starting a new application, and shows up in the year-over-year rollover list once
   it has at least one season logged.

## Rules and edge cases

- A funder record is permanent and shared across every season; the yearly attempt
  (open, in progress, submitted, awarded, and so on) is a separate thing entirely.
  See `application-pipeline.md` for that half.
- Adding a NEW funder is deliberately open to anyone with write access, including
  students, because finding new prospects is everyday work. Editing, archiving, and
  deleting an EXISTING funder is management-only, so a mistaken edit cannot quietly
  change a relationship record everyone else is relying on.
- Deleting a funder is blocked while it has even one season's application attached,
  so a funder can never vanish while leaving orphaned history behind. Archiving a
  funder that has history is fine; it just hides the funder from the default list.
- The "may be named publicly" flag defaults to off and must be turned on by hand.
  This is a genuine consent flag, not a formality: a future public-facing page (not
  built yet) only ever names a funder when this flag is on.
- Search only matches the funder's name, not its notes or website.

## What it needs to remember

For each funder: its name, what kind of organization it is (a formal grant program,
a private foundation, a corporate sponsor, an in-kind gift, an individual, or
something else), how the relationship began (a cold application, a mentor's
connection, a parent's connection, coming through a robotics-specific program, or
something else), a website link, a link to its application portal, free-text notes,
whether it has agreed to be named publicly, and whether it is archived.

## What the screen looks like

The list is a simple searchable table; the detail page is a summary card plus a
season-by-season history list.

```
+--------------------------------------------------+
| Funders                              [+ New funder]|
+--------------------------------------------------+
| Search funders...                    [ Archived ] |
+--------------------------------------------------+
| Example Aerospace          corporate sponsor  2027 |
| Example Foundation         foundation      2026,2027|
| Example Robotics Fund      grant program        2027|
+--------------------------------------------------+
```

```
+--------------------------------------------------+
| Example Foundation                                |
| foundation - mentor connection                    |
+--------------------------------------------------+
| [ Website ]  [ Application portal ]                |
| Public sponsor page: may be named (consent on file)|
| Notes: ...                          [Edit][Archive]|
+--------------------------------------------------+
| Applications by season                             |
| Season 2027   $5,000 awarded          [Awarded]    |
| Season 2026   due Nov 1               [In progress]|
+--------------------------------------------------+
```

## How to check it works

- [ ] A plain student can open the funders list and a funder's detail page, but sees
      no Edit, Archive, or Delete buttons.
- [ ] A student granted write access can add a new funder from the list page.
- [ ] That same student, without management access, does NOT see an Edit button on
      an existing funder's detail page.
- [ ] Someone with management access can edit a funder, archive it (it disappears
      from the default list), and unarchive it (it reappears).
- [ ] Deleting a funder that already has a season's application on file is blocked
      with a clear message; deleting one with no applications succeeds.

## Related

- `application-pipeline.md`: the yearly attempts that hang off each funder.
- `data-model.md`: how a funder relates to its applications.
- `roles-and-access.md`: the write vs. management distinction used throughout.
