# VIP contacts

**Who uses it:** students granted the editor role, mentors, admins (staff only for edits)
**Part of:** The Pearadoc
**Builds on:** `../roles-and-access.md`

## Why it exists

A team keeps a working list of the adults who help make outreach possible:
sponsors, judges, alumni, and other friends of the program, with contact
details attached. That is personal information about real adults, so it
needed a home useful to the people who actually reach out to them, without
being visible to the whole team.

This section is described here only as a pattern; no real contact
information is shown anywhere in this blueprint.

## What it does

- Lists contact cards: a name, contact details, organization and role, and
  freeform notes.
- Is visible only to people with editing rights (the editor role or staff);
  a plain member never sees this page or even its link in navigation.
- Limits editing and removing a contact to staff specifically, even though
  viewing is open to any editor.
- Excludes contacts entirely from site-wide search, so personal information
  never surfaces through a search meant for outreach history.

## How it flows

1. An editor or staff member sees a "Contacts" link in navigation that
   nobody else sees.
2. They open it and browse the list, with organization and role shown for
   context.
3. If they are staff, they can add a new contact or edit an existing one;
   an editor who is not staff can look but not touch.

## Rules and edge cases

- The page checks who is allowed to view it on the server, not just by
  hiding a navigation link, so it cannot be reached by guessing the page's
  address either.
- A plain member is never shown that this page exists at all.
- This is the one place in the app where "who can view" and "who can edit"
  do not line up the usual way: viewing is broader (editors and staff), but
  editing is narrower (staff only), the opposite of most other sections.

## What it needs to remember

For each contact: a name, email, pronouns, organization, job title, an
associated team if relevant, college, shirt size, and freeform notes.

## What the screen looks like

A simple list of contact cards.

```
+--------------------------------------------------+
| VIP Contacts                                      |
+--------------------------------------------------+
| Marie Curie                              [Edit]   |
|  (email on file)                                  |
|  Judge, Example Aerospace                          |
+--------------------------------------------------+
```

## How to check it works

- [ ] As a plain member, confirm there is no Contacts link anywhere in
      navigation, and visiting the page directly redirects away (should
      NOT be reachable).
- [ ] As an editor who is not staff, open Contacts and confirm reading
      works but there is no Edit button.
- [ ] As staff, add and then edit a contact successfully.
- [ ] Search the site for a contact's name: confirm nothing about that
      contact appears (should NOT show up in search).

## Related

- `../roles-and-access.md`
- `global-search.md`
- `editor-roster.md`
