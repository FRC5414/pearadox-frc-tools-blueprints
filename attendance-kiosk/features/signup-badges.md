# Sign-up chips on the mentoring wall

**Who uses it:** mentors (running a mentoring session from a kiosk device),
students (seeing whether they are expected)
**Part of:** Attendance Kiosk
**Builds on:** [mentoring-toggle.md](mentoring-toggle.md),
[roster-wall.md](roster-wall.md)

## Why it exists

Students sign up for mentoring sessions ahead of time in the team's
membership system. On the day, the mentor running check-in stands at a
device showing the wall of everyone signed in to the shop, and had no way to
tell who had actually signed up for this session. Tapping the right people
meant remembering a list or checking a phone. A small chip on each tile
answers "who was I expecting?" at a glance, without ever deciding who is
allowed to be marked.

## What it does

- On a device pointed at a mentoring session, a student who is signed in and
  also on the sign-up list for a session dated today gets a small chip in
  the corner of their tile.
- There are three kinds of chip, matching the three lists in the membership
  system:
  - **Signed up** (solid gold): they hold a spot and still need mentoring
    hours.
  - **Helper** (blue): they hold a spot but have already met their mentoring
    hours requirement, so they are there to help, not to earn.
  - **Interested** (hollow gold): they said they were interested but do not
    hold a spot yet.
- A tile shows one chip. A spot beats interest, and "signed up" and
  "helper" never appear together because hours belong to the student, not
  the session.
- Tapping the tile opens the usual panel, which now lists the session names
  under each kind that applies to that student.
- The Students heading shows a quiet count line such as "3 signed up, 2
  helpers, 1 interested", so the mentor can compare the room to the list.
- Chips are shown for students only, never for mentors or teachers.

## How it flows

1. A student signs up, withdraws, shows interest, or has their hours
   approved in the membership system. That system works out which chip (if
   any) applies and copies the result onto the student's person identity in
   the kiosk's own table, as a short list of dates, session names, and
   kinds.
2. The same copy is refreshed for everyone once a night, and a staff button
   in the membership system refreshes it immediately for someone who needs
   it fixed right now.
3. When the wall loads on a mentoring device, it looks only at entries whose
   date is today in the team's time zone and draws the chips.
4. Entries for other days are ignored, so a stale list quietly stops
   showing instead of lingering.

## Rules and edge cases

- **A chip is a hint, never a filter.** Anyone signed in stays visible and
  toggleable, with or without a chip. A walk-up student the mentor decides
  to include is a normal, deliberate choice.
- **The kiosk never reads the sign-up system directly.** The membership
  system pushes finished answers into the kiosk's identity records, the same
  way names, photos and warning rings arrive. This keeps the wall's refresh
  cheap and keeps the two systems loosely coupled.
- **Helper means "there to help", decided where the hours live.** The
  membership system decides it from approved mentoring hours, not from
  whether the drive uses spots. A failed lookup answers "not a helper",
  which is the safe old behavior.
- **Old data is never wrong, only less specific.** If an entry arrives with
  no kind, the wall treats it as "signed up", so either side can be updated
  first.
- **Missing or malformed data shows no chip.** Display-only features fail
  quiet.
- **Only mentoring devices show chips.** A normal sign-in kiosk stays
  uncluttered; the chip is for the person running the session.
- The chip colors are chosen to stay distinct from the other tile markers:
  green means mentoring now, red and amber are requirement warnings.

## What it needs to remember

Each person identity carries an optional short list. Every entry holds a
date, the session's name, and one of the three kinds, plus a "last
refreshed" time. Nothing else about sign-ups lives in the kiosk.

## What the screen looks like

A tile with a small gold, blue, or outlined chip in the top corner, and a
count line in the Students heading.

```
+--------------------------------------------------+
| STUDENTS (14)      3 signed up, 2 helpers, 1 interested |
| [pic][signed up]  [pic][helper]  [pic][interested] |
| M. CURIE          A. LOVELACE    R. FRANKLIN        |
+--------------------------------------------------+
```

## How to check it works

- [ ] Sign a student up for today's session in the membership system, sign
      them in at the kiosk, and refresh: a solid gold chip shows on a
      mentoring device and the tap panel names the session.
- [ ] Give a student approved mentoring hours that meet the requirement:
      after the refresh their chip turns blue.
- [ ] Mark a student interested without a spot: they get the hollow chip.
- [ ] Sign in a student who is on no list: no chip, and you can still
      toggle them.
- [ ] Look at an ordinary sign-in kiosk: no chips appear there.
- [ ] A student signed up only for a future date shows no chip today.

## Related

- [mentoring-toggle.md](mentoring-toggle.md): the markers these chips sit
  beside
- [wall-alerts.md](wall-alerts.md): the other values the membership system
  pushes onto tiles
