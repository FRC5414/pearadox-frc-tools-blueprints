# Data model

What this tool remembers, in plain language. No table or column names, just
concepts and how they connect.

## The record types this tool owns

**Event fix.** A correction an editor makes to the TIGER events list: a merge
of several rows, or a change to one row's series, name, date or people number.
It remembers who made it, when, a short summary, and whether it is waiting
for a mentor, approved, undone, or replaced by a newer fix. It also lists the
outreach hour entries it touches, with how each looked before (so undo works)
and how it looks after. The entries themselves belong to the central tools
and are not copied here.

**Impact document.** One item in the Impact Library: a name, a description,
a link to the real file, one status (evergreen, current-and-dated, needs an
update, planned, or archived), who worked on it, and a plain-language note
of when it was last refreshed. Documents stand alone; they do not connect
to anything else here.

**Outreach event.** One thing the team ran or attended: a name, when it
started and for how long, a general category and a more specific category,
where it happened, headcounts (outside attendees, team members, VIP
guests), free-text notes on what went well, what went poorly, and stories
worth keeping, and whether it is an old "legacy" record. An event can
optionally belong to one recurring series.

**Team (assisted).** A robotics team this team has helped: which program it
competes in, its team number if it has one, its name, its general
location, and freeform notes. A team can have many assists.

**Assist.** One specific time this team helped another team: which team,
the date, where, what kind of help it was, a free-text note of exactly what
happened, and an optional cost. Every assist belongs to one team, or rarely
to none, if the team could not be identified.

**Robot.** One robot this team has built: a name, the season it was built,
its current working condition, whether it is ready to demo, and links to
its photos, reveal video, code, and CAD files. Robots stand alone.

**VIP contact.** One adult contact who supports the team's outreach: name,
email, pronouns, organization and role, an associated team if relevant,
college, shirt size, and notes. Contacts stand alone and are visible to a
much smaller audience than everything else.

**Category vocabulary.** The fixed lists of allowed general and specific
categories an event can use, so category spelling never drifts over the
years.

**Edit record.** A permanent log entry: which record was touched, what
kind of record, who touched it, whether it was created, changed, or
removed, a short label, and when. Every edit anywhere in the site writes
one of these.

**Editor role.** A yes-or-no flag on a student's account, granted from this
app's own roster page, that lets them add and edit records the same as
staff.

## Shared with the rest of the team's tools

**Event series.** A recurring event's name and notes, kept centrally so
every team tool that cares about events reads the exact same list. A
series can have many of this app's own outreach events attached to it, and,
from a separate volunteer-hours part of the team's tools, many logged hours
and short written notes about why the event mattered. This app reads the
series list and the hours logged against it; it owns neither.

**Photos.** A completely separate photo library tool holds the team's
photos and tags them by event name. This app only asks that tool, live,
for a handful of already-approved photo thumbnails to show on a series
page; it keeps none of its own.

## How it all connects

```
Team ----< Assist >---- (kind, date, cost, notes)

Outreach event ----(optional)----> Event series (shared)
                                        |
                          Volunteer hours + notes (shared, not owned here)
                                        |
                                    Photos (separate tool, read only)

Approved outreach hour entry (shared) <---- Event fix (changes)
                                                   |
                                                   +-- the entries it touches,
                                                       with before and after

Impact document        (stands alone)
Robot                  (stands alone)
VIP contact            (stands alone, restricted visibility)

Every add / edit / delete anywhere ----> Edit record (permanent log)
```
