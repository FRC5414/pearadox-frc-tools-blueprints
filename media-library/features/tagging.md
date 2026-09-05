# Tags and the shared vocabulary

**Who uses it:** any member with library access can add tags; a curated list
keeps values consistent
**Part of:** Media Library
**Builds on:** `browse-and-search.md`

## Why it exists

Once folders stopped being the organizing system (see `browse-and-search.md`),
tags had to be the whole system, and that only works if the values stay
consistent. Without a shared, curated list, the same idea ends up spelled
three different ways across hundreds of files, and the filter rows fill up
with near-duplicates.

## What it does

- Every photo, video, or file can carry any number of tags.
- Each tag has a kind, which is what sort of fact it states, and a value.
  The kinds are: which activity or program it was part of, the year it is
  from, the exact event, what is actually pictured, which robot appears, and
  two automatic ones set for you (what type of file it is, and how long a
  video runs).
- A tag's value must come from an approved shared list for its kind, except
  the exact-event kind, whose values instead come from the team's single
  shared list of events, kept in one place so every tool that mentions an
  event agrees on its name.
- Anyone with library access can add an existing approved tag to any file;
  it takes effect immediately.
- Each kind shows a short, one-line explanation of what it is for, right
  where you pick a value, on hover on a computer and on tap on a phone, so a
  new member can tell an activity apart from a subject without opening a
  help screen.
- A dedicated admin screen lists every approved value by kind for reviewers
  and staff to manage.

## How it flows

1. A member opens a photo, or the optional tagging pass right after upload.
2. They pick a kind and start typing; matching existing values appear as
   they type.
3. Picking a value adds it immediately.
4. Removing a tag they added themselves, or any tag at all if they are a
   reviewer or staff, is one tap.

## Rules and edge cases

- **This library never tags who is in a photo, on purpose.** Only what is
  happening gets tagged (an activity, a subject, a robot), never a person's
  identity. This was a deliberate decision against building any
  person-tagging feature at all, made specifically because these are often
  photos of minors: a searchable "who is in this photo" feature was judged
  not worth the risk for a team media library, however convenient it might
  sound.
- The exact-event kind is the one kind that can never be proposed as a
  brand-new value (see `tag-suggestions.md`). Its values only ever come from
  the team's single shared event list, never a typed-in value, so a
  mass-tagging rule or a busy uploader can never invent an event that does
  not really exist. If an event gets renamed later, older tags carrying the
  old name stay pointed at it until someone retags them by hand.
- An activity tag is not the same thing as an upload link (`upload-links.md`):
  an activity is one of the real organizing tags stored on a file, while an
  upload link is only a shortcut that applies a set of tags automatically at
  upload time. A team member reported genuine confusion between these two
  ideas early on; the fix was clearer wording and the one-line explanations
  described above, not a redesign of either feature.
- The curated list keeps browsing consistent, but see `tag-suggestions.md`
  for how a genuinely new value gets added to it.

## What it needs to remember

- **A tag**: a kind, a value, whether it was set automatically or by a
  person, and if by a person, who.
- **A vocabulary entry**: an approved value for a kind, so filters and
  pickers know what already exists.

## What the screen looks like

The tag editor inside the full-size viewer:

```
+--------------------------------------------------+
| Tags: [camp x] [Winter Showcase x] [electrical x] |
| + Add a tag                                        |
|   kind: [subject v]  value: [type to search...]   |
|   (What is actually in the picture, like           |
|    electrical or wiring. Add as many as fit.)      |
+--------------------------------------------------+
```

## How to check it works

- [ ] Add an existing tag to a photo; it appears immediately on that photo
      and in the matching filter row's count.
- [ ] The exact-event tag picker only ever offers values from the shared
      event list, never a free-text box.
- [ ] There is no way anywhere in the tool to tag a specific person's
      identity.
- [ ] Remove a tag you added yourself; a tag someone else added cannot be
      removed by a plain member, only by a reviewer or staff.

## Related

- `browse-and-search.md`
- `tag-suggestions.md`
- `upload-links.md`
- `drive-indexing.md`
- `../roles-and-access.md`
