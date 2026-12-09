# Competition Scheduler

Who is in the pit, who is scouting, who is on media, and who is on drive team,
for every time slot of a competition weekend, generated fairly from when people
say they are available, and readable on a phone with no signal.

[![The schedule grid editor with a cell picker open and live findings](previews/01-schedule-grid-editor.png)](previews/01-schedule-grid-editor.png)

*The grid editor: role rows by time-slot columns, a cell picker open with
ranked candidates, a live findings list, the shift counter, and role shares.
Mockup with invented data; [more screens](#what-it-looks-like) below.*

## The problem it solved

Every competition got its own spreadsheet grid: people down the side, half-hour
slots across the top, a lead filling cells by hand the night before while
trying to remember who had a band concert Saturday morning, who had already
scouted six hours, and who had never been in the pit. The grid was different
every event, students screenshotted it and lost the screenshot, and a change on
Saturday morning reached about half the team. The scheduler replaced the grid
with a generator and the screenshot with a page that works in a venue with no
signal.

## Who uses it

- **Every team member on the event roster**: enters availability and role
  preferences before the event; reads their own shifts during it.
- **Schedule leads**: set up the event, generate the draft, adjust it on a
  grid, publish.
- **Mentors**: everything, plus granting the schedule lead role from the
  roster page and minting a display link for the pit laptop.

## What it does

- **Event setup**: days, time slots (30 or 60 minutes), and roles (pit crew,
  scouting, media, drive team, pit support for other teams), from templates
  for a regional versus an offseason event with two robots.
- **Match play, lunch, and playoffs**: jobs can follow a side program or the
  match blocks, keep fewer seats at lunch or in the playoffs, and playoff
  scouting goes to leads without counting toward the scouting minimum.
- **Availability**: each member marks when they are and are not there, or a
  per-day hour budget for part-timers.
- **Role preferences**: each member ranks roles; leads can seed preferences
  from a portal interest poll instead of asking twice.
- **The generator**: builds a full draft that gives every student a scouting
  minimum, keeps shifts in roughly one-hour blocks, honors all-day roles like
  drive team, spreads roles by target shares, and warns when a student is
  overscheduled or barely scheduled.
- **The grid editor**: click a cell to assign, replace, or move someone in a
  dialog, multi-slot assignment, pit scouting pairs, optional who-is-free
  rows, jobs in sections, coverage gaps and rule warnings shown live.
- **Publish and the companion page**: publishing freezes a version; every
  member opens the event's companion page, adds it to their home screen, and
  sees their own shifts and who else is on with them, offline.
- **Pit display**: a link for a venue laptop that shows the current and next
  slots for everyone, and keeps the last good grid up if the wifi drops.
- **Copy an event, export**: start next year's event from this one; export to
  a spreadsheet for the people who insist.
- **Roster sync**: build the event roster from the portal's sign-up drive.

The `features/README.md` file lists every feature file, marked core or nice to
have.

## What it looks like

These are illustrative mockups built with invented data, not screenshots of the
live tool. [previews/](previews/) holds every image and the HTML page each one
was rendered from, which you can open in a browser.

| [![Availability entry](previews/02-availability-entry.png)](previews/02-availability-entry.png) | [![Generated schedule](previews/03-generated-schedule-warnings.png)](previews/03-generated-schedule-warnings.png) |
|---|---|
| **Availability entry.** The nudge box for people who have not answered yet, the add-a-block form, and the list of entered blocks, including one synced from a sign-up drive. | **Generated schedule.** The results after pressing Generate: errors and warnings grouped for review, next to the shift counter, role shares, and per-role coverage. |
| [![Companion page](previews/04-my-schedule-companion.png)](previews/04-my-schedule-companion.png) | |
| **Companion page.** The member's view of today's shifts, with the current shift and the next one highlighted, and who else is on with them, shown here on a desktop browser. | |

<p align="center"><a href="previews/02-availability-entry-phone.png"><img src="previews/02-availability-entry-phone.png" alt="Availability entry on a phone" width="200"></a> <a href="previews/04-my-schedule-companion-phone.png"><img src="previews/04-my-schedule-companion-phone.png" alt="The companion page on a phone" width="200"></a><br><em>On a phone, left to right: the availability form stacked for a narrow screen, and the companion page showing today's shifts with the current and next ones highlighted.</em></p>

## A weekend in the life

Two weeks out, a lead creates the event from the regional template and syncs
the roster from the portal's sign-ups; forty people appear. Everyone gets a
nudge to enter availability, and thirty-six do (the lead chases four). Friday
before the event the lead clicks generate: a full draft appears in seconds
with three warnings (two students under the scouting minimum because they are
only there Saturday afternoon, one mentor with a coverage gap at lunch). The
lead fixes them on the grid in five minutes and publishes. Thursday morning at
the venue, a student opens the companion page from their home screen with no
signal and sees "Scouting 9:00 to 10:00, then pit 10:00 to 11:00." A drive team
change at 2 pm goes out as a new published version and their page updates the
next time they have a bar of signal.

## Design decisions that matter

- **The app generates; humans adjust.** The lead's job moved from filling
  cells to reviewing warnings.
- **Fairness rules are explicit and tunable.** A scouting minimum applies to
  students only (mentors and parents are there for coverage, not fairness);
  the target shift block is one hour; free-time warnings fire below and above
  named thresholds; share targets are soft and normalize when they do not sum
  to 100. The tuning constants are admitted guesses awaiting a season of use,
  and the docs say which.
- **Part-time is a budget, not a window.** People say "I can do four hours
  Saturday," not "9 to 1," because that is how they actually talk.
- **Fair means an equal share of your own time.** Balancing raw shift counts
  punished people who came for one day. The generator balances utilization
  and then rebalances the finished grid.
- **Repair over refuse.** If the only way to give a student a scouting shift
  is to vacate one of their other slots, the generator does it and surfaces
  the gap as a warning rather than leaving the student under the minimum.
- **Match play is modeled as a window, not a schedule.** The tool knows when
  matches, lunch, and playoffs happen so it can staff jobs only then, but not
  which match a given driver plays. The offseason template assigns a second
  robot's rotation all day and leaves the per-match split informal.
- **The companion page is a separate, tiny site.** Offline-first, one event
  per link, no sign-in, nothing to break at the venue.

## How it fits with the other tools

Sign-in and roster come from the portal. The scheduler reads the portal's
interest polls (to seed role preferences, matching option names to role names
at import and flagging anything unmatched) and event sign-ups (to build the
roster), and links each event to the portal's event registry. Standalone,
leads enter rosters and preferences directly. See
[shared/building-one-tool-standalone.md](../shared/building-one-tool-standalone.md).

## What is in this folder

1. This file, then [START-PROMPT.md](START-PROMPT.md).
2. [roles-and-access.md](roles-and-access.md) and [data-model.md](data-model.md).
3. [features/README.md](features/README.md), then one feature at a time:
   setup, availability, generator, grid, publish, companion.
4. [how-we-built-it.md](how-we-built-it.md) and
   [limitations-and-backlog.md](limitations-and-backlog.md).
5. [previews/](previews/): every mockup as an HTML page you can open in a
   browser, plus its PNG render, all invented data.

## If you only want the idea

Slots, roles, availability, a generator with a handful of fairness rules, and
a phone page that works offline. The generator is the interesting engineering;
the offline page is what students will thank you for.
