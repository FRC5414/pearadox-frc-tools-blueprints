# Drive access group

**Who uses it:** administrators
**Part of:** Media Library
**Builds on:** `roster-management.md`, `photo-viewer.md`

## Why it exists

Drive's own player checks the viewer's Google account, so full-size video
opens only for people who belong to the storage drive. Adding students by hand
every season does not scale. One Google Group sits on the drive as a viewer,
and this feature works out who should be in it.

## What it does

- A card on the roster page computes who belongs in the group from team
  standing plus media access.
- It takes a pasted member export from the Google admin tools and compares.
- It produces two lists to apply by hand: people to add, and people to remove.
- It shows names, never addresses, on screen. Addresses exist only in the
  copy and download output, because that is what gets pasted back in.
- Each person's Google address is their account email unless someone has set
  a different Google address on the shared account.
- People whose address may not work (for example a school-district address) are
  flagged, not left out, since nothing can tell for sure.

## How it flows

1. An administrator exports the group's current members and pastes the text.
2. The card lists additions and removals.
3. The administrator applies them in the Google admin tools.

## Rules and edge cases

- No Google write permission is involved, and nothing is changed anywhere.
- An address in the group that matches nobody on the roster is never proposed
  for removal, and an oversized removal list trips a guard that tells the
  administrator to stop and check.
- Teachers are never in the list, since they use the normal library read only.
- Viewers who lose standing drop out at the next run.

## What it needs to remember

Nothing new here. The optional alternate Google address lives on the shared
account.

## How to check it works

- [ ] A student with media access and good standing appears under additions.
- [ ] A student who lost standing appears under removals.
- [ ] A non-administrator cannot see the card.

## Related

- `roster-management.md`
- `photo-viewer.md`
