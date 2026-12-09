# Public gallery

**Who uses it:** anyone, no account needed
**Part of:** Media Library
**Builds on:** nothing

## Why it exists

The team used to post photos on an outside photo hosting site so sponsors,
family, and the public could browse without needing an account. Replacing
that site meant keeping the same "anyone can look, nobody needs to sign in"
experience, even though the internal library holds a lot of unpublished
material (including photos of minors) that must never be open to the public.
The answer is a front page that only shows what someone deliberately chose to
publish.

## What it does

- The home page shows a scrolling grid of every photo and video a reviewer
  has chosen to make public, newest first.
- No sign-in is required. It works the same for a stranger, a sponsor, or a
  team member who has not signed in yet.
- A branded top bar and a hero introduce the page. Above the photos sit cover
  tiles for published events, categories, and seasons (see `albums.md`), built
  only from published photos.
- A theme toggle switches light and dark, and the choice follows the person
  across the team's tools.
- Visitors can filter by tag (activity, year, event, subject) and search by
  name or tag, the same way the internal library works.
- Tapping a tile opens it full size, or plays it, right on the page (see
  `photo-viewer.md`), with Share and Download buttons.
- A visible "Team sign in" link switches a team member into the internal
  library once they sign in.
- If nothing has been published yet, a friendly placeholder message shows
  instead of an empty page.

## How it flows

1. A visitor opens the site's home address. No account is offered or needed
   to see anything on this page.
2. The newest published photos and videos show first.
3. The visitor narrows the results with tag filters, a search box, or both.
4. Scrolling down loads more automatically.
5. Tapping a tile opens the full-size viewer; browsing here never changes
   anything on the server, since it is entirely read-only.
6. A team member can tap "Team sign in" and land back on the internal
   library once they have signed in.

## Rules and edge cases

- Only files a reviewer explicitly published show up here (see
  `publishing.md`). Uploading a file, or a reviewer approving it into the
  internal library, does not by itself make it public.
- This page never reveals which internal folder a file came from and never
  links to the private original. It only ever points at the separate public
  copy of a file.
- The page is refreshed on a timer rather than freshly built on every single
  visit, so a newly published file can take up to roughly half an hour to
  show up here. The internal library always reflects the true current state
  immediately; only this public page has the delay.
- Because this is the one page anyone can hit with no account, every request
  it makes is limited per visitor, so a sudden burst of traffic (a shared
  link going around) cannot overload the hosting plan.
- There is no way for a member of the public to ask for a photo to be taken
  down from this page; only a signed-in reviewer can unpublish something.

## What it needs to remember

Nothing beyond the general photo/video record described in `data-model.md`.
The one fact this page cares about is whether a file has been published; see
`publishing.md` for how that gets decided.

## What the screen looks like

A simple header, a row of tag filters, a search box, and a grid of tiles.

```
+--------------------------------------------------+
| Team Media                       [Team sign in]  |
+--------------------------------------------------+
| Activity: camp | outreach | build   Season: 2026 |
| Search...                                        |
+--------------------------------------------------+
| [thumb] | [thumb] | [thumb] | [thumb]             |
| [thumb] | [thumb] | [thumb] | [thumb]             |
| ... (loads more on scroll) ...                    |
+--------------------------------------------------+
| A public gallery from Example Robotics. Team      |
| members: sign in above.                           |
+--------------------------------------------------+
```

## How to check it works

- [ ] Open the home address in a private browser window with no account.
      Published photos and videos show up.
- [ ] An unpublished, internal-only photo does not appear anywhere on this
      page, including in search results, even if you know its exact name.
- [ ] Filtering by a tag narrows the grid correctly.
- [ ] A pending (not yet reviewed) upload never appears here.

## Related

- `browse-and-search.md` (the internal version of this same filtering)
- `photo-viewer.md`
- `publishing.md`
- `roles-and-access.md`
