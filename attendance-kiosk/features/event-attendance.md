# Taking attendance at a special event

**Who uses it:** mentors (setting up and starting a session), students
(scanning normally)
**Part of:** Attendance Kiosk
**Builds on:** [scan-in-and-out.md](scan-in-and-out.md)

## Why it exists

Not every gathering is a normal build-season meeting. A team runs summer
camps, demos for the public, and pipeline meetings where older students
mentor a younger robotics program (an FLL or FTC team, the elementary and
middle-school levels that often feed into an FRC team). Those need
attendance taken too, sometimes on a device away from the shop entirely,
and the hours from them usually should not blend into the same bucket as
regular meeting attendance. This feature lets a staff member point any
kiosk device at a named event ahead of time, so scans made on it during
that event are automatically tagged as belonging to it.

## What it does

- A mentor sets up an event ahead of time with a short label, a general
  kind (a demo, a camp, a pipeline meeting, or other), and which hours
  category it should feed: a "mentoring" credit for older students helping
  younger teams, a general outreach credit, or no hours credit at all
  (just an attendance record).
- A staff member points a kiosk device at one of these events using the
  brief staff unlock (see [roles-and-access.md](../roles-and-access.md)).
  While active, a persistent on-screen label names the event and its hours
  category, so nobody signing in is left guessing what they are signing
  into.
- Every sign-in made on that device while the event is active is tagged
  with the event, instead of counting as a plain meeting visit.
- Ending the event clears the label from every device pointed at it at
  once, not just the one used to end it, so a mentor cannot forget to turn
  it off on a second device.
- A device can leave an event on its own (going back to normal meeting
  mode) without ending the event everywhere else, useful when the event
  is still running on another device.
- A device cannot be in both practice mode and pointed at an event at the
  same time.

## How it flows

1. A mentor creates the event ahead of time (label, kind, and hours
   category) from the team's admin tools.
2. At the event itself, a staff member picks that event from the kiosk's
   event menu (behind the staff unlock) and starts the session on that
   device.
3. A persistent banner confirms the event and its hours category; everyone
   signs in and out normally from that point on, and each of their visits
   is tagged with the event.
4. When the event wraps up, a staff member ends it, which clears the
   banner from every device that was pointed at it.
5. The tagged visits later show up under that event's hours category
   wherever the team reviews and credits hours (see
   [counting-hours.md](counting-hours.md)), separately from regular
   meeting attendance.

## Rules and edge cases

- **The hours category is decided when the event is created, not guessed
  from its label or kind.** A camp and a demo can both exist, but only the
  chosen category decides whether its hours feed mentoring credit, general
  outreach credit, or nothing.
- **A person can only be signed into one thing at a time.** Scanning in for
  an event while already signed in for a regular meeting closes the
  regular visit first; there is no such thing as being "in" for two things
  at once.
- **A device left pointed at an event that never gets formally ended keeps
  tagging new sign-ins with it**, including sign-ins on a later day. A team
  building this should have a plan for staff remembering to end sessions,
  since nothing currently ends a forgotten event on its own overnight.
- **Ending a special event does not automatically sign everyone out of
  it.** A staff member typically follows up with the ordinary end-of-meeting
  bulk sign-out (see [staff-tools-on-the-wall.md](staff-tools-on-the-wall.md))
  separately.
- Starting or ending a session, or switching which event a device points
  at, all require the same brief staff unlock used elsewhere in the tool.
  Ordinary scanning during an active event needs no unlock at all.

## What it needs to remember

For each event: its label, its kind, which hours category it feeds, and
whether it is still running. For each visit made during an event: which
event it belongs to, in addition to the usual arrival and departure times.

## What the screen looks like

Two sentences: while an event is active, a solid colored banner sits above
the normal kiosk screen naming the event, and the same scan box works
underneath it exactly as it does for a regular meeting.

```
+--------------------------------------------------+
|  EVENT: Fall Robotics Camp  (Outreach hours)      |
+--------------------------------------------------+
|                 [ Scan or type ID ]               |
+--------------------------------------------------+
```

## How to check it works

- [ ] Create a test event, point a kiosk at it, and scan a known ID in:
      the visit should be tagged with that event, and the banner should
      name it correctly.
- [ ] End the event from one device while a second device was also
      pointed at it: the banner should clear on both devices.
- [ ] Confirm a person cannot be signed in for a regular meeting and an
      event at the same time: signing them in for the event while they
      already have an open regular visit should close the regular one.
- [ ] Try switching a device into practice mode while it is pointed at an
      active event: it should refuse, matching
      [practice-mode.md](practice-mode.md).
- [ ] Confirm a visit tagged to an event with "no hours credit" shows up
      as attendance but contributes nothing to any hours total.

## Related

- [scan-in-and-out.md](scan-in-and-out.md): the ordinary sign-in flow this
  feature tags rather than replaces
- [mentoring-toggle.md](mentoring-toggle.md): a lighter-weight way to mark
  mentoring during a REGULAR meeting, instead of a separate event
- [counting-hours.md](counting-hours.md): how an event's hours category
  turns into credit
