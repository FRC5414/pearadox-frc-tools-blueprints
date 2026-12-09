# Hosting and costs

Everything runs on free tiers except the domain. This file is what we wish we
had known about those free tiers before students depended on them. Attach it
to your AI before the first deploy.

## What we use

| Piece | Service | Plan | Cash cost |
|---|---|---|---|
| Hosting for every web app | Vercel | Hobby | Free |
| Database, file storage, scheduled jobs' data | Supabase | Free | Free |
| Domain and DNS | A domain registrar | One domain, one subdomain per tool | About the price of a pizza per year |
| Photos and videos | Google Drive via Google Workspace for Nonprofits | Nonprofit edition | Free once approved (the approval takes weeks and some paperwork) |
| Chat and digests | Slack | Free | Free |
| Email (verification codes, reminders) | A transactional email service | Free tier | Free at a team's volume |
| One AI feature (grant answer extraction) | An LLM API | Pay per use | A few dollars a month at most |
| Code | GitHub | Free | Free |

Total: the domain, plus whatever your AI coding tool costs you.

## Your own domain is not optional

School networks filter the web. Ours blocks the generic hosting addresses
every free plan gives you (the kind that ends in the hosting company's own
domain) and intercepts
traffic to several developer sites. Anything students or a kiosk will use from
school must be served from **your team's own domain**, with one subdomain per
tool. Add the DNS record before you share a link (some networks cache "that
address does not exist" for an hour), and never hardcode a hosting address in
a redirect.

## Deploys

Every push to the main branch deploys that app. Two Hobby-plan gotchas:

- The free plan only builds pushes whose commit author is a member of the
  hosting account. A push from another author looks fine in git and quietly
  deploys nothing. Set the commit author in each repo once.
- Check that the hosting project tracks the same branch your repo uses as its
  default, or pushes build previews and the live site never changes.

## The compute budget that can pause everything

The Hobby plan gives the whole account a fixed number of active-CPU hours per
month, shared by **all** projects, and going over can pause every project at
once, including the kiosk at the shop door. Deploys and builds come from a
separate pool; runtime is what counts: server code answering requests, and the
per-request middleware that checks sign-in.

We hit 100% once. Rules since then, for every tool:

1. No page refreshes itself faster than every 30 seconds, and any page that
   refreshes on its own pauses while its tab is hidden.
2. A page that polls asks one batched question, not five small ones.
3. The sign-in middleware skips static files (images, scripts) so it does not
   run on them.
4. Scheduled jobs stay daily and trivial.
5. Anything always-on (a wall display, an auto-refreshing dashboard) gets its
   request rate estimated out loud before it ships.
6. A wall display slows itself down when nothing is happening. Our kiosk asks
   every 30 seconds while people are signing in, every few minutes when the
   room is empty during the day, rarely overnight, and not at all while its
   tab is hidden; any scan snaps it back to fast at once. That one change cut
   the kiosk's share of the budget more than anything else we tried.

## Region

Pin every app's server functions to the region where your database lives. The
default region is usually on the other coast, which adds a cross-country round
trip to every database query. On pages that make a dozen queries, that is the
whole difference between snappy and sluggish.

## The database free tier

- **Pauses after a week of inactivity.** A tiny scheduled job that reads one
  row daily keeps it awake. Over the summer, a team's tools can go quiet long
  enough to pause.
- **Returns at most 1000 rows per query and drops the rest silently.** See
  [one-shared-database.md](one-shared-database.md).
- **Storage is enough for documents and thumbnails, not for video.** Photos and
  video live in Google Drive; the database holds a searchable index of them.
- **File storage is one pool for every app on the project.** When one tool
  started keeping larger photo previews, we gave it a hard size budget it
  stops at, because a full bucket breaks uploads in every other tool too.
  Any feature that stores files automatically needs a ceiling like that.
- **Backups on the free tier are limited.** Keep your own scheduled export and
  test a restore once.

## Google Workspace for Nonprofits

The media library depends on it: shared drives that the organization owns
(not a student's personal account that graduates), a service account the app
uses to read and write, and generous storage. Approval requires proving
nonprofit status and a website with a physical location and a contact email.
Start the paperwork months before you need it.

## What to tell your AI

- "Hobby hosting plan. Pin functions to the database's region. No client
  polling faster than 30 seconds; pause polling while the tab is hidden; keep
  middleware off static assets; keep crons daily."
- "Serve from a subdomain of the team's domain. Never hardcode the hosting
  address."
- "Free database tier: add a daily keepalive; page every read that can exceed
  1000 rows; set up a scheduled backup export."
