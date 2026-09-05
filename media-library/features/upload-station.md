# Upload station (shared lab computer pattern)

**Who uses it:** anyone at a shared, walk-up computer; set up by staff
**Part of:** Media Library
**Builds on:** `uploading.md`, `roster-management.md`

This feature is a **pattern**, worth copying only if your team actually has a
shared computer used by many people for uploading (for example, a lab machine
used to empty memory cards after an event). If everyone uploads from their
own device, skip this one.

## Why it exists

A shared lab computer gets used by many different people back to back.
Asking each of them to sign into their own personal account on a shared
machine, then remembering to sign back out, is both a hassle and a privacy
risk: a signed-in session left open on a shared computer stays open for
whoever uses it next. This same shape is worth reusing for any tool that gets
used at a shared, walk-up computer, not just this one.

## What it does

- A staff member with the management grant starts "station mode" on a shared
  computer from the roster page, giving it a short label like "Media lab."
- Starting a station signs out any personal account that was open on that
  browser, and from then on that browser is locked to the upload page only.
- Every upload from a station requires picking "who this is from" from a
  list of current team members before anything uploads, since the machine
  itself has no identity of its own. That choice is credited exactly like a
  normal sign-in would be.
- Every upload from a station always waits for review, even when the chosen
  person is staff, since the machine cannot actually verify who is sitting
  in front of it.
- A staff member can end station mode from the same roster page at any time,
  returning that browser to normal.
- Station mode also expires on its own after a while, as a safety net in
  case nobody remembers to end it.

## How it flows

1. A staff member signs into the shared computer with their own account just
   long enough to start a station from the roster page; that personal
   session on the machine ends immediately as part of starting it.
2. Anyone approaching the machine sees only the upload page. No personal
   account is required or possible there.
3. Each person picks their own name from the list before uploading their
   files.
4. Their upload lands in the review queue, credited to the name they picked,
   with a note that it came through the shared station.
5. A staff member can end the station from the roster page whenever it is no
   longer needed.

## Rules and edge cases

- A station is not a member of the internal library in any sense. From a
  station, nobody can browse the library, review anything, or manage tags.
  The only thing a station computer can ever do is add a new pending upload.
- The "who is this from" list only offers current members in good team
  standing, plus staff, so a stale or former member can never be picked.
- The picker's choice cannot be changed after the fact, because the chosen
  name also becomes part of where the file is filed in storage. Getting it
  right at upload time matters more than it would for an ordinary tag, since
  there is no "fix it later."
- This pattern generalizes well beyond media. Any shared, walk-up computer
  used by many people for one specific task (checking in for attendance,
  requesting a part) benefits from the same shape: a machine-level session
  with no personal login, a required "who is this really from" step, and a
  staff-controlled start and stop from wherever that tool manages accounts.

## What it needs to remember

- **A station**: a label, who started it, and when it expires or was ended.
- On each uploaded Asset, which station (if any) it came through.

## What the screen looks like

The required picker at the top of the upload page in station mode:

```
+--------------------------------------------------+
| Media lab (upload station)                        |
| Who is this from?   [Search a name...        v]   |
+--------------------------------------------------+
| [Choose files]                                     |
+--------------------------------------------------+
```

## How to check it works

- [ ] Start a station; the browser is signed out of any personal account and
      locked to the upload page.
- [ ] Try opening the internal library or review queue from the station
      browser; both are refused.
- [ ] Upload as a station, picking a staff member's name; it still lands in
      the review queue rather than auto-approving.
- [ ] End the station from the roster page; the browser returns to a normal
      sign-in prompt.

## Related

- `uploading.md`
- `roster-management.md`
- `review-queue.md`
