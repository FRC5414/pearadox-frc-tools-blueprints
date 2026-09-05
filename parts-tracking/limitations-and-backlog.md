# Parts Tracker: limitations and backlog

Honest gaps, in plain language. No dates, nothing security-related.

## Functional gaps

- **No run records, and no home for a cutting program.** Parts that share
  material, thickness, and tool can be grouped into a "run" for viewing, but
  there is no way to turn that grouping into a named, workable record, and
  no honest place to attach a cutting program file: a program is written for
  a whole batch, not for one part, so it has nowhere to live yet. The plan
  is to use the grouping view first and add a real run record only if that
  turns out not to be enough.
- **No "supersede" flow for a re-cut.** When a part is redesigned and
  re-cut under a new batch version, there is no guided way to link the old
  part to its replacement and cancel the old one's remaining work in one
  step; it has to be done by hand today.
- **No outgoing notifications.** Nothing posts a message anywhere (a chat
  channel, an email) when a part is submitted or completed; everyone has to
  come check the tool itself.
- **No inventory or purchasing.** There is no tracked stock of raw material
  or hardware, and no request-to-purchase flow; those stay outside this
  tool for now.
- **No CAD bill-of-materials sync.** The CAD cross-check audit is
  verification only; there is no feature that imports a full parts list
  from the design software and keeps it up to date automatically. This may
  not be worth building at all for a team whose workflow centers on
  finished drawings rather than a live CAD-to-shop pipeline.
- **No printable labels or a public shop-status display.** Nothing
  generates a scannable label for a finished or in-progress part, and there
  is no always-on wall display of the queue.
- **No saved filter presets, activity feed, export, or bulk actions.** The
  queue's filters reset each visit (beyond what is in the current page
  address), there is no single feed of recent activity across every part,
  no way to export the queue's contents, and every action happens one part
  at a time.
- **No photo of a finished part**, and no dedicated "ready for pickup" list
  for the people who asked to receive it.
- **3D-printed parts have no drawing-file upload.** Only cut and machined
  parts get the drawing upload and its inline preview; a printed part is
  represented only by its linked model file.

## Operational constraints

- **A shared, free database plan caps how many rows one request can return**,
  and silently drops anything past that cap rather than erroring. Any list
  that could grow large (a full history, a full roster) has to be read in
  pages with a stable sort order, or it will quietly go incomplete the
  moment a team's data outgrows one page. This is not specific to this
  tool; see `shared/one-shared-database.md`.
- **A shared, free file-storage plan caps total storage.** Drawing uploads
  are capped small per file on purpose, and the much larger 3D-print model
  files are never uploaded at all, only linked, specifically to protect
  that shared budget.
- **A shared, free hosting plan caps background compute across every tool
  the team runs, not just this one.** This is why the queue has no fast
  auto-refresh: a polling screen that refreshes too often, multiplied
  across several tools and several open browser tabs, can use up a shared
  monthly budget fast enough to affect every other tool at once.
- **A school's network firewall can block a hosting platform's default web
  address.** This is why the tool has to be served from the team's own
  domain name rather than whatever the free address would otherwise be.
- **One numeric threshold in the drawing checks is a guess, not a confirmed
  shop number:** how much material must be left between a hole and the
  nearest edge or neighboring hole. It was set by working backward from one
  real accepted part specifically so it would not raise false alarms, and
  is clearly labeled as a placeholder in that feature's own file. Replace it
  once a real number exists.
- **Some material codes in the stock list are best guesses**, pending
  confirmation against a real part name for the less common stock (certain
  plastics and wood products); they are easy to correct in a small,
  editable list once confirmed.
- **Drawing files do not always record their own units**, so the checks
  fall back to a plausibility guess (does this measurement make more sense
  as inches or as millimeters) when a file is silent about it.
- **The CAD cross-check audit only knows about documents someone has
  linked.** A subsystem whose design document has never been linked cannot
  be audited at all; there is no automatic discovery of new documents.
- **Known tool, drill, and tap sizes are a maintained list, not a live
  inventory.** The drawing checks are only as accurate as that list; a
  newly stocked bit or bore size has to be added by hand.

## User-experience rough edges

- **No in-app help yet.** Plain-language help text for people using the
  submit form, the queue, or a part's page is planned but not built; new
  users currently learn the tool by being shown it.
- **Drawing problems are not filterable in the queue.** There is no "only
  show me parts with a drawing problem" filter, even though the queue shows
  a small marker per part; scanning by eye is the only way today.
- **The powder-coat queue cannot be filtered by finish color**, so an
  operator batching one color still has to scan the whole coating queue by
  eye.
- **Only two finish colors are supported today**; adding more is a small,
  contained change, but it has not been generalized into a settings list of
  its own.
- **Deleting a part has no separate, durable log of who deleted what and
  why**, beyond a private, developer-facing record; since deleting a part
  removes its whole history along with it, there is nothing else left to
  consult afterward.
- **Dark mode's contrast could use another pass** in a couple of spots; it
  is functional but not fully polished.

## Related

- [data-model.md](data-model.md)
- [features/README.md](features/README.md)
