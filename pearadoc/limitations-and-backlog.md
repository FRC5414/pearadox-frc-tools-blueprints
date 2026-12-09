# Limitations and open wishes

Honest gaps, in plain language. Nothing here is urgent; it is simply what
is left to build or accept.

## Functional gaps

- **No automatic dead-link checking yet.** Many outbound links point at
  documents, photos, and videos hosted elsewhere; if one of those moves or
  gets deleted, nothing currently notices. The plan is a scheduled check
  that flags dead links onto the needs-attention list, not built yet.
- **No "who has been keeping this updated" view.** The edit history exists
  and could be summarized into a contributor-credit view for recognizing
  who does the maintenance work, but that summary view is not built.
- **No one-click export for an award submission.** Pulling filtered stats
  and evidence lists together for an award essay is currently a manual job
  of browsing and copying. The TIGER events list covers one section of it
  with a spreadsheet download, but the rest, and filling in the award's own
  documentation form straight from the site, are wishes, not features yet.
- **The TIGER events list has no people total.** It cannot honestly add up
  estimates until the many spellings of one event are grouped under shared
  series, which is slow, manual work done in the central tools.
- **A fix only reaches the central records on a mentor's approval,** and the
  attendance wall copy of a student's hour status can lag until the next
  morning after a date fix changes what counts for the year.
- **No way for a student to request editor access from inside the app.**
  Getting the role still means asking a mentor some other way; there is no
  in-app request button yet.
- **The single "add an assist" form on a team's page is a plain field
  list.** For teams that get logged often, a quicker team-number-first
  shortcut there, beyond the full batch tool, has been suggested but not
  built.

## Operational constraints

- **The hosted database quietly cuts off any single read at about a
  thousand rows.** Every list in this app pages through results in a loop
  to work around it, but any new feature that reads data must remember to
  do the same, or it will silently show an incomplete list once the team's
  history grows past that size.
- **The app is hosted on a free tier shared with the rest of the team's
  tools**, so it is built to be lightweight: pages load fresh on every
  visit rather than running expensive background jobs, and anything that
  runs continuously, rather than only when someone is looking at a page,
  is deliberately avoided.
- **The team's own school network blocks the hosting provider's default
  web address.** The app must be reachable at the team's own web address,
  not the hosting provider's default one, or people on school networks
  simply cannot load it.
- **Search relies on a straightforward text match today.** It works well
  at the amount of history one team builds up over several years; a much
  larger archive might eventually need a proper search index instead.
- **Recurring-event grouping only shows what has already been attached.**
  An event that has not been attached to its series yet by an editor
  simply will not show up grouped, even if years of volunteer hours
  already reference that same event.

## Rough edges

- **Category options are a fixed list someone has to update.** Adding a
  genuinely new kind of event or a new kind of help means adding it to
  that list first; the app deliberately never invents a new category on
  its own from typed text, to keep the vocabulary from drifting.
- **The photo strip depends entirely on a separate tool's data staying in
  sync by name.** If an event gets renamed in the shared list, its photos
  do not automatically follow; someone has to notice and retag them.
- **Some older pages have not been fully updated for a newer visual theme
  option (like a dark color scheme)** and can look slightly inconsistent
  there; it is a cosmetic gap being closed gradually rather than all at
  once.
