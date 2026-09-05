# Limitations and backlog

Honest gaps and open wishes. No dates, nothing security-related; just what
does not exist yet or works less smoothly than it could.

## Functional gaps

- **No one has built a way to automatically give team members full viewing
  access to the underlying storage itself.** The small preview images in the
  browsing grid work for everyone, since they are copied into the app's own
  storage ahead of time, but full-size viewing and video playback embed the
  storage provider's own viewer, which checks that provider's own separate
  access rules. A signed-in member can end up seeing thumbnails everywhere
  but getting an access-denied page the moment they try to actually watch a
  video, unless the storage side is separately configured to allow it. A
  sketched fix (not built) would keep every member's account synced into one
  access group automatically from the roster, so access revokes and
  restores itself the same way the rest of this tool's access already does;
  a cheaper partial fix is to store a second, larger preview image so most
  photos (though not video) need no special access at all.
- **This library does not tag who is in a photo.** That is a deliberate
  design decision described in the tagging feature file, not a missing
  feature waiting to be built.
- **Renaming an event in the shared event list does not update tags that
  already used the old name.** Files tagged with an event before it was
  renamed keep the old name until someone retags them by hand. There is no
  automatic rename-propagation.
- **Removing a value from the shared tag vocabulary does not clean up files
  that already carry it.** Those tags keep showing up in filters and search
  as if nothing happened; there is no bulk cleanup tool for this yet.
- **Taking a whole event's worth of published files back down at once
  ("unpublish everything matching this filter") is not built.** The
  multi-select tool covers this today, a batch at a time, which is fine for
  a typical event but tedious for a very large one.
- **Migrating an existing, pre-existing media archive into this system is a
  manual, one-time bulk-copy step**, not an automatic import. A team with
  years of existing photos on another platform should expect to plan and run
  that copy themselves.

## Operational constraints

- **The shared database this design relies on silently cuts off very large
  single reads past a fixed row limit.** Any query across "every file" or
  "every roster member" has to explicitly page through results in batches
  rather than trusting one request to return everything; a team missing this
  detail will eventually see rows quietly go missing from a very large
  library or roster with no error at all.
- **Free-tier storage limits apply to both halves of this design.** The
  small hosting plan used for preview images typically comes with a modest
  free storage allowance, so a very large archive of previews eventually
  needs either a paid tier or a different storage backend just for those
  previews. Separately, how much actual photo and video storage your team
  gets depends entirely on your Google Workspace plan; check your plan's
  total pooled storage before committing to a design like this one for a
  large existing archive.
- **The hosting plan's compute budget is shared across every tool a team
  runs on it, not just this one.** A feature that polls the server
  constantly, or renders freshly on every single visit, eats into that
  shared budget. This is why the public gallery is served from a
  periodically refreshed cache rather than rebuilt on every visit, and why
  nothing in this tool polls in the background.
- **Video files report no built-in capture date at all.** An old video
  uploaded without a manual year override defaults to its upload date,
  which can be wrong, and can only be corrected afterward by hand.
- **A school or venue network firewall can block a hosting provider's
  default domain.** If a team's build ends up living only at a default
  hosting domain rather than the team's own address, expect some school or
  venue networks to block it outright; plan on using your own domain name
  for anything that needs to work on a managed network.

## Rough edges

- The bulk "publish everything matching this filter" button does not show a
  running count of how many files that will affect before you confirm; you
  find out afterward from the progress indicator.
- There is no one-tap "copy the public link" button after publishing a file;
  finding the public copy's link today means opening the public gallery and
  locating it there.
- The empty state shown before anything has ever been published is a plain,
  generic message rather than anything more polished.
- A small number of roster entries can show up labeled only by an internal
  ID number instead of a real name, when that person's profile in the shared
  account system is incomplete. Fixing that is outside this tool; it shows
  the name correctly the moment the shared profile is complete.
