# Media Library

The team's photos and videos, searchable by season, event, and tag, over files
that stay in Google Drive, with a public gallery that needs no sign-in.

[![The internal library with a facet rail and a grid of tiles](previews/01-library-facets-grid.png)](previews/01-library-facets-grid.png)

*The internal library: a facet rail for type, category, season, event,
subject, and robot, next to a grid of photo and video tiles, some marked
Public. Mockup with invented data; [more screens](#what-it-looks-like) below.*

## The problem it solved

Photos lived in three places: a paid photo-hosting subscription that a
graduating student's parent had set up, a shared drive full of folders named
by whoever uploaded, and everyone's phones. Finding "the good robot photo from
last year's district event" for a grant application meant asking in Slack and
hoping. Video was too big for the photo site and sat on camera cards. The
library replaced the subscription and the guessing with one searchable index
over Drive, where the storage is free at nonprofit scale and the files are
already the team's.

## Who uses it

- **Anyone**: the public gallery of published items.
- **Team members**: the full internal library, browsing and downloading, and
  tagging.
- **Contributors**: upload after events.
- **Reviewers** (students leaders or mentors): approve uploads, manage the tag
  vocabulary, publish to the public gallery.
- **Mentors**: everything, including rescans, tag rules, upload stations, and
  granting roles from the roster page.

## What it does

- **Facets, not folders**: browse by category, season, event, subject, and
  visibility; search; no folder tree anywhere in the interface. Files still
  live in Drive folders, and the index derives tags from folder paths using
  editable path rules.
- **Lightbox**: opens any item in Drive's own player, so video just works.
- **Indexing**: a crawl of the shared drives builds and refreshes the index,
  generates thumbnails, and is safe to run again (a second crawl changes
  nothing).
- **Uploads**: straight to Drive from the browser, with a required minimum of
  tags, a year override (video has no capture date, so it would otherwise land
  in the upload year), and an optional pass to tag each photo.
- **Upload links**: a shareable link that collects everyone's photos from one
  event into a collection.
- **Review queue**: uploads from contributors wait for a reviewer; staff
  uploads are approved on the spot.
- **Tags and suggestions**: a curated vocabulary per tag kind; anyone can
  propose a new value with "did you mean" matching; reviewers approve, merge,
  or reject.
- **Publishing**: a reviewer publishes items, one at a time or many at once,
  by copying them to a second public drive; visibility becomes a facet.
- **Bulk tagging**: select many items, tag them all.
- **Event tags from the registry**: event names come from the portal's shared
  event list, so every tool spells them the same way.
- **Upload station**: a shared lab computer that uploads with a "who is this
  from" picker and no personal sign-in.

The `features/README.md` file lists every feature file, marked core or nice to
have.

## What it looks like

These are illustrative mockups built with invented data, not screenshots of the
live tool. [previews/](previews/) holds every image and the HTML page each one
was rendered from, which you can open in a browser.

| [![Lightbox view](previews/02-lightbox.png)](previews/02-lightbox.png) | [![Upload form](previews/03-upload-form.png)](previews/03-upload-form.png) |
|---|---|
| **Lightbox view.** The full-screen lightbox open on one item, with its tag chips, the tag editor, and the previous, next, and close controls. | **Upload form.** The file picker, per-file progress and status, the year override, and the tag pickers, including one proposed new tag. |
| [![Review queue](previews/04-review-queue.png)](previews/04-review-queue.png) | [![Public gallery](previews/05-public-gallery.png)](previews/05-public-gallery.png) |
| **Review queue.** Tag suggestions waiting for a decision, above a grid of pending uploads with approve and reject actions. | **Public gallery.** Facet chips, search, a grid of published items, and a link to team sign-in. |

<p align="center"><a href="previews/05-public-gallery-phone.png"><img src="previews/05-public-gallery-phone.png" alt="The public gallery on a phone" width="200"></a><br><em>On a phone, the facet chips wrap onto their own rows above a two-column grid of tiles.</em></p>

## An event in the life

Saturday night after a competition, a mentor posts the upload link for the
event in Slack. Six students upload 300 photos from their phones; each upload
lands with the event and season already set from the link, and each student
adds a subject tag or two. A reviewer opens the queue Sunday, approves the
batch, selects the forty best, and publishes them: they appear in the public
gallery within the hour. In February a business-team student searches
"robot, district event, last season" in the internal library and downloads
the three photos the grant application needs.

## Design decisions that matter

- **Drive is the storage; the app is an index.** Files never move into the
  app's own storage. Google Workspace for Nonprofits makes the space free, and
  the files outlive the app.
- **Two drives, one line.** The archive drive is never shared broadly.
  Publishing copies a file into a separate public drive. Nothing in the
  archive can leak by a permission slip.
- **No folder navigation.** Folders are for the crawler; people get facets.
- **Season is the calendar year the content is from**, not the FRC season and
  not the upload year, and a manual tag always wins over a derived one.
- **Categories, collections, and tags are three different things** and the
  docs explain each in a sentence, because students confused them.
- **Publishing is human judgment behind a dialog.** There are deliberately no
  person tags of any kind and no enforced media-release check; a reviewer
  decides, and the dialog reminds them what to look for.
- **Every derived value is re-derivable.** Change a path rule, press
  "re-derive all tags," and the index catches up without touching a file.

## How it fits with the other tools

Sign-in and roster come from the portal; a mentor gets "manage media" in the
portal, and the contributor, reviewer, and member sub-roles are granted on this
tool's roster page. Event tags are validated against the portal's event
registry. The Pearadoc shows this library's thumbnails for each event through
read-only links. Standalone notes:
[shared/building-one-tool-standalone.md](../shared/building-one-tool-standalone.md).

## What is in this folder

1. This file, then [START-PROMPT.md](START-PROMPT.md).
2. [roles-and-access.md](roles-and-access.md) and [data-model.md](data-model.md).
3. [features/README.md](features/README.md), then one feature at a time:
   indexing, the library, uploads, review, publishing.
4. [how-we-built-it.md](how-we-built-it.md) and
   [limitations-and-backlog.md](limitations-and-backlog.md).
5. [previews/](previews/): every mockup as an HTML page you can open in a
   browser, plus its PNG render, all invented data.

## If you only want the idea

A searchable, faceted index over Google Drive with uploads, a review step,
and a public gallery fed by copying to a second drive. Google Workspace for
Nonprofits is the enabling piece; start that paperwork first.
