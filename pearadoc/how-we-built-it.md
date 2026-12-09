# How we built it

One web app, on a free hosting plan, sharing one Postgres database with the
rest of the team's tools.

## The stack

- **Next.js**, a web app framework, hosted on **Vercel**'s free tier. Every
  page loads fresh data on every visit rather than caching a stale copy,
  which is simple to reason about at this scale.
- **Supabase**, a hosted Postgres database, shared with every other tool
  the team runs. This app owns its own set of tables and reads, but never
  writes, a few tables owned by sibling tools.
- **Sign-in through the team's central portal.** This app never asks
  anyone to make a new account or log in itself; it trusts a secure cookie
  the portal already set for the whole team domain, the same way every
  sibling tool does. Someone who is not signed in is sent to the portal's
  login and returned here afterward.
- **A private storage bucket, owned by a separate photo library tool**,
  holds team photos. This app only asks for short-lived, read-only links
  to a handful of thumbnails; it never uploads anything there itself.
- **The Blue Alliance**, a free public database of competition robotics
  teams, optionally fills in a team's name and location automatically when
  someone adds it by number, so nobody has to type an already-public
  team's name by hand. It is entirely optional: without it, names are
  simply typed in.
- **A spreadsheet-reading import script**, run once from a developer's own
  machine, translated years of history from a spreadsheet into this app's
  database (see `features/one-time-import.md`). It is not part of the live
  app.

## Decisions worth copying

- **One shared database, one set of tables per tool.** Instead of each
  internal tool standing up its own database, everything lives in one
  Postgres project, with each tool's tables clearly its own. Anything
  genuinely shared, like the team's member list or the recurring-event
  list, lives in exactly one place and every tool reads it, rather than
  each tool keeping its own copy that can drift out of sync.
- **Filter and sort logic is written as small, pure functions with no
  database or network calls**, tested on their own. The page just calls the
  function and displays what comes back. This made it possible to test
  tricky rules (like "a selected filter chip should never disappear, even
  at zero results") without spinning up the whole app.
- **One reusable pop-up form, driven by a per-record-type field list**,
  powers every add, edit, and delete across the whole app, instead of
  hand-building a separate form for each record type. The list of allowed
  choices in every dropdown comes from the exact same source the
  server-side validation uses, so the form can never offer a choice the
  server would reject.
- **Every write goes through one small set of helper functions** that also
  write the permanent edit-history log, so there is no way to add a record
  without it being logged; logging is not something every page has to
  remember to do on its own.
- **Database reads that could return more than about a thousand rows use a
  paging loop**, because the hosted database quietly cuts off any single
  request at that size. A page that looks complete but is silently missing
  rows is a nastier bug than a slightly slower page.
- **A page that depends on a sibling tool's data (like the photo strip) is
  written to fail silently.** If the photo tool cannot be reached, that
  section is simply left off the page rather than breaking the whole page.
- **Search is a straightforward substring match across a handful of
  tables**, not a dedicated search engine. At the amount of data one team
  accumulates, that is plenty fast; a proper full-text search index is an
  upgrade to reach for only if it stops being enough.

## Lessons

- **A total that cannot be trusted is worse than no total.** The TIGER
  events list first showed a grand total of people reached. Because one event
  shows up as several rows, each carrying the whole crowd, the total counted
  the same people many times, and one student's wild guess dominated a year.
  We removed it and show a middle estimate per row instead. Add a total back
  only after the underlying rows are grouped.
- **Let people fix the data, but make a second person confirm.** Typed
  event names and dates were messy, and waiting for staff to fix each one
  would never finish. Letting editors fix rows at once, flagged until a
  mentor approves, kept the list useful while keeping the shared records
  safe. Write back to the shared records only on approval, and only the one
  or two fields that are really being corrected.
- **Keep a shared tool's private fields private.** The name and people
  number an editor types live only in this app. The central tool keeps the
  student's original wording forever because other tools read it; changing it
  from here would have broken them.
- **Admit by list, not by exclusion.** The gate used to turn away parents and
  let everything else in. When a teacher account type appeared, that quietly
  let teachers act like students. Now the app names the account types it
  admits, refuses the rest, and treats teachers as read only at every layer.

## What this tool depends on from the portal

A standalone build needs to replace each of these:

- **Sign-in and session.** Who is currently browsing, and whether they are
  signed in at all.
- **The member directory and roles.** Whether someone is a student, staff,
  or something else, and their name for display.
- **Permission flags.** A simple per-account list of extra abilities (like
  this app's editor role), stored centrally and granted per app.
- **Good standing.** Whether a student currently qualifies for access,
  based on a rule the central system owns, not this app.
- **The shared recurring-event list.** A standalone build could either keep
  its own list of series, or skip the series idea entirely and let events
  simply repeat under the same name.
- **The photo library integration.** Entirely optional; a standalone build
  can simply skip photo strips.
