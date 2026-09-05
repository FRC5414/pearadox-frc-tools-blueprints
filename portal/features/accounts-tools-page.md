# The Tools page: a hub for every sibling tool

**Who uses it:** students, staff (parents currently excluded, see rules)
**Part of:** Portal
**Builds on:** [accounts-sign-in.md](accounts-sign-in.md), [accounts-roles-and-permissions.md](accounts-roles-and-permissions.md)

## Why it exists

As the team built more and more separate tools, each living at its own web
address (a parts tracker, a sponsorship tracker, an outreach history site,
a media library, a scheduler), there was no single place that told a
student or mentor what tools even existed, what each one was for, or how to
get into it. People learned about a new tool by word of mouth or a chat
message that got buried and forgotten.

## What it does

- One hub page lists every tool the team runs, one card per tool.
- Every card names the tool, gives a one-line tagline, a short
  plain-language description of what it's for, who it's meant for, and
  exactly how someone gets access (signs in with the same account; needs a
  specific grant from a particular roster page; open to the public; and so
  on).
- Each card links straight to that tool's own address.
- A tool can also publish its own short "what's new" feed of recent
  changes, written in plain language for a non-technical reader. The hub
  page pulls in a handful of the newest entries from every tool that
  publishes one and shows them right on that tool's card.
- If a tool's feed can't be reached when the hub page loads, that one
  card simply says its changes are unavailable right now, instead of
  breaking the rest of the page.
- Some entries in a tool's feed are marked staff-only and are hidden from
  students on this hub page, even though the underlying feed itself has no
  sign-in requirement of its own (another tool has to be able to read it
  without one, to build this same hub).
- The hub page is linked from the main navigation for students and staff.

## How it flows

1. Someone signs in and opens the tools hub from navigation.
2. They see a card per tool: what it does, who it's for, how to get in.
3. They read a few recent changes right on the card, with a way to see
   more.
4. They click through to whichever tool they need.

## Rules and edge cases

- Access rules are written as plain sentences on each card, never as a raw
  permission name, so a student reads something like "ask a mentor to add
  you from that tool's roster page" rather than technical jargon.
- A tool that doesn't yet publish a changes feed is simply left without
  that section on its card; it's never shown as broken.
- Staff-only feed entries are filtered out for students on this hub page,
  but the feed they came from is not actually private, since a different
  tool's server has to be able to read every entry (staff-only or not) to
  assemble this same hub. So the staff-only flag only ever controls what's
  DISPLAYED here, and nothing marked staff-only should ever say more than
  would be fine to show on a fully public page.
- One tool gets one card, kept in a simple ordered list an admin can
  reorder just by editing that list; no separate reordering control exists
  in the interface.
- Parents currently get no link to this hub, because every one of today's
  sibling tools sends a parent's sign-in straight back to their own family
  dashboard rather than into the tool itself. A tool actually built for
  parents would need to be added to their navigation as its own deliberate
  decision.

## What it needs to remember

For each tool: its name, address, tagline, description, who it's for, and
how access works. Separately, for each tool that supports it, the short
list of its own recent plain-language change notes.

## What the screen looks like

```
+--------------------------------------------------+
| Pearadox Tools                                     |
+--------------------------------------------------+
| [Parts Tracker]           [Media Library]          |
| Submit and track parts.   Team photos and video.   |
| Who: design & fab teams   Who: everyone            |
| Access: portal login,     Access: public gallery,  |
|  fabricator grant to move  full library needs login|
|  parts along                                       |
| Recent changes: ...       Recent changes: ...      |
| [ Open ]                  [ Open ]                 |
+--------------------------------------------------+
```

## How to check it works

- [ ] Open the hub while signed in as a student: cards for every live tool
      appear, with staff-only change notes absent.
- [ ] Open it as staff: the same cards now also include staff-only notes.
- [ ] **Should NOT work:** if one tool's change feed is broken or slow,
      the rest of the hub page should still load normally and show every
      other tool's card.

## Related

- [accounts-roles-and-permissions.md](accounts-roles-and-permissions.md)
- [accounts-student-sub-roles.md](accounts-student-sub-roles.md)
