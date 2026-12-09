# Upload links

**Who uses it:** reviewers create them; anyone with the link can upload
through it
**Part of:** Media Library
**Builds on:** `uploading.md`

## Why it exists

The team's old photo hosting site let anyone send in photos for one event
through a single shared link, which made after-event roundups painless.
Replacing that site meant keeping the exact same "send us your photos from
this event" workflow, without asking every contributor to understand the
tag system first.

## What it does

- A reviewer creates a named, shareable link tied to a fixed set of tags
  (typically one specific event).
- Anyone who opens the link lands on the ordinary upload page, already
  filled in with those tags, so they never pick any tags themselves.
- Files uploaded through the link still follow the normal approval rule:
  staff uploads are automatic, everyone else's wait for review.
- Reviewers manage the list of active links from an admin screen: create,
  rename, deactivate.
- Deactivating a link stops it from accepting new uploads without touching
  anything already uploaded through it.

## How it flows

1. A reviewer creates a link for an event: a short readable name and the
   tags every upload through it should carry.
2. The reviewer shares the link's address with whoever has photos to
   contribute, whether or not that person normally uses this tool.
3. Each person who opens the link uploads exactly like the normal flow,
   minus the tag-picking step.
4. Files show up tagged consistently once approved.

## Rules and edge cases

- A link's tags apply at the moment of upload, alongside anything else that
  would normally be required. Editing a link's tags later never changes
  files already uploaded through it.
- Deactivating a link does not remove or hide its past uploads. It only
  stops new ones.
- Student-facing wording for this feature deliberately says "upload link,"
  not the internal name for the underlying idea. An earlier version used a
  word that also sounds like "a group of related photos," and a team member
  reported real confusion between that meaning and tags, which are the
  tool's actual grouping system. Renaming only the wording (not the
  underlying feature) fixed the confusion.
- A link can optionally be opened to people with no account (see
  `guest-upload-links.md`). That is a separate switch, off by default.
- A link on its own grants no extra access. Someone who is not otherwise
  allowed to upload still cannot use the link; a link only supplies tags,
  never permission.

## What it needs to remember

An upload link: a name, a short address-friendly identifier, the fixed set
of tags it applies, and whether it is currently active.

## What the screen looks like

```
+--------------------------------------------------+
| Upload links                        [+ New link]  |
+--------------------------------------------------+
| Winter Showcase   camp, Winter Showcase   [Active]|
| Fall Demo Day      outreach               [Off]   |
+--------------------------------------------------+
```

And the upload page when opened through one:

```
+--------------------------------------------------+
| Uploading through: Winter Showcase                |
| (files here get: camp, Winter Showcase)            |
+--------------------------------------------------+
```

## How to check it works

- [ ] Create a link, open it in a private window as a contributor, upload a
      file, and confirm it carries the link's tags with none picked by hand.
- [ ] Deactivate a link; new visits stop accepting uploads.
- [ ] Someone without upload access still cannot upload through a link,
      even though they can see the link's landing page.

## Related

- `uploading.md`
- `guest-upload-links.md`
- `review-queue.md`
- `tagging.md`
