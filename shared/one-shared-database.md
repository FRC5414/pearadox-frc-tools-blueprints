# One shared database

Every tool that stores data uses one hosted Postgres database (the driver
trainer keeps nothing of its own; its saved runs live in the portal). That
choice made single sign-on, a shared roster, and cross-tool features
(attendance feeding the portal, media photos showing in The Pearadoc) almost
free. It also means a
careless change in one tool can break another in production. These are the
rules that let one database serve every app safely.

## Ownership by prefix

Every table belongs to exactly one tool, and the name says which: the parts
tracker's tables all start with one prefix, the grants tracker's with another,
and so on. The portal owns every table that existed before the siblings did,
including the account and roster tables, plus the shared event registry.

- **A tool never alters a table it does not own.** Reading is fine; everyone
  reads the roster.
- **All schema changes are additive**: new tables, new columns. Nothing is
  renamed or dropped while another tool might be reading it.
- **The scripts that create a tool's tables live in that tool's repo**, in
  numbered files, run by hand against the database.
- **One named exception per tool**: a sibling's roster page may write its own
  student sub-role labels onto the shared account record, and nothing else.

Each repo has an **ownership test** that scans the code for every table and
storage bucket it touches and fails if any of them belongs to someone else.
That test is what turns a rule in a document into something an AI cannot
forget.

Storage buckets (for uploaded files) follow the same rule. The portal owns the
roster photos and proof-of-hours uploads, the parts tracker owns drawing files,
the media library owns thumbnails. A tool that needs to show another tool's
files gets read-only signed links, never upload or delete.

## Server-only access

No browser ever talks to the database. Every app's server code holds the
database's privileged key in an environment variable and enforces its own
sign-in and permission checks before touching anything. This is simpler than
row-level security policies for a team-sized system with a handful of
developers, and it means one place per app to audit.

The cost is that the key is powerful. It lives only in the hosting platform's
secret settings and a local file that is never committed. No script that reads
production data is run casually.

## The 1000-row cap

The database's API returns at most 1000 rows per request and **silently drops
the rest**. A query that works for a 60-student roster breaks quietly the
first time a season has more quiz attempts than that. We shipped this bug: a
training progress grid showed some students as incomplete because their
records were beyond row 1000.

The rules now:

- Any read that could grow past 1000 rows (whole tables, per-season
  collections, "everything for these 80 students") pages through results with
  a stable sort order until a page comes back short.
- A hand-written smaller limit is the same bug in disguise. A test scans the
  code for large fixed limits and for paging loops without a sort order.

Tell your AI about this on day one. It will not assume it.

## Time

Every timestamp is stored as a plain integer of seconds since 1970 (Unix
time), and every "which day was that" calculation uses one named time zone
(ours is US Central). Attendance at 11:30 pm and 12:30 am on the same night
must land on the right days; deadlines at "midnight" must mean the team's
midnight, not the server's. Pick your zone once and write it in the context
file.

## Shared reference data

Some lists are infrastructure, not features:

- **The roster and permissions** (owned by the portal, read by all).
- **The event registry**: the single list of the team's recurring events
  ("Christmas Parade", "District Championship"). It began inside The Pearadoc
  and moved to the portal once three tools needed it; a list three apps read
  is infrastructure like the roster. Only the portal edits it. Each event has a
  kind (a free label) and a derived "counts for outreach hours" flag, and the
  rule that keeps it cheap is that no consumer app ever compares kind names;
  they read the flag. Adding a kind is one line in the portal and no change
  anywhere else.
- **The active season**: one setting the portal owns.

## A development copy

Building against the live database with real student records is how mistakes
become incidents. The pattern we moved to: a second, free database project
refreshed one way from production with names and contact details
anonymized, a marker table that exists only in the copy, and scripts that
refuse to run against a database without the marker. Each repo's local
settings point at the copy; only deliberately named scripts read production.

## Backups

The free tier's automatic backups are thin. Keep your own: a scheduled export
of the database to a private location, a page on the admin side that shows
when the last backup ran, and a written, tested recovery step. Test the
restore once before you need it.

## What to tell your AI

- "One Postgres database, shared by every app. Each app owns tables by prefix
  and never alters another app's. Additive changes only. Write an ownership
  test."
- "Database access is server-side only, with the privileged key in an
  environment variable. Every route checks sign-in and permission first."
- "Every read that can exceed 1000 rows must page with a stable sort."
- "Timestamps are Unix seconds. Day bucketing uses [your time zone]."
