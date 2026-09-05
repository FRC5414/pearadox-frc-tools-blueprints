# Marking who is mentoring right now

**Who uses it:** mentors (starting the session and toggling students),
students (toggled by a staff member or by tapping their own tile)
**Part of:** Attendance Kiosk
**Builds on:** [event-attendance.md](event-attendance.md),
[roster-wall.md](roster-wall.md)

## Why it exists

Sometimes only part of a normal meeting is a mentoring activity: a
younger robotics team (an FLL or FTC team) visits the shop while a regular
build meeting is already underway, and only some of the students in the
room are actually helping them. Treating this like a full separate event
(see [event-attendance.md](event-attendance.md)) would be the wrong tool:
those students are still at the regular meeting, still signed in normally,
and only some of the room is involved. This feature layers a lightweight
"who is mentoring right now" toggle on top of an ordinary meeting, instead
of creating a second, separate attendance record for anyone.

## What it does

- A mentor starts a mentoring session tied to a time window (for example, a
  couple of hours in the middle of a longer meeting), using the same brief
  staff unlock used elsewhere.
- While that session is running, tapping a student's tile on the wall (or
  using a simple mobile-friendly toggle page meant to be used from a
  phone) marks them as currently mentoring, or un-marks them if they
  already were.
- A student currently marked as mentoring gets an obvious green ring
  around their tile on the wall, readable from across the room, on top of
  their normal sign-in status.
- The student's normal attendance is completely untouched: they still
  have one ordinary open visit, exactly as if this feature did not exist.
  This is not a second sign-in, just a marker layered on top.
- If a student is toggled as mentoring while they do not actually have an
  open regular visit (they have not signed in yet, or already signed out),
  the toggle still records the intent but a clear warning explains that no
  mentoring time will be credited until they sign in normally.
- Mentoring credit only ever applies to time that overlaps three things at
  once: the mentoring session's own time window, the time a student was
  actually marked as mentoring, and the time they were actually signed in.
  Forgetting to end the mentoring session on time causes no harm, since
  credit never extends past the session's own window regardless.

## How it flows

1. A mentor starts a mentoring session with a time window, while a regular
   meeting is already underway.
2. As the visiting younger team's activity happens, a mentor (or a student
   themselves, by tapping their own tile) toggles which students are
   actively mentoring, on and off, as they come and go from that role
   during the meeting.
3. The wall shows a green ring on anyone currently marked as mentoring, so
   it is obvious at a glance who is doing what.
4. Students keep signing in and out of the regular meeting completely
   normally the whole time; this feature never touches that.
5. Afterward, mentoring hours are worked out from the overlap between each
   student's mentoring toggles, the session's time window, and their
   actual attendance, and those hours are reviewed before they count (see
   [counting-hours.md](counting-hours.md)).

## Rules and edge cases

- **This never creates a second attendance record.** A common mistake
  building something like this is to treat "mentoring" as its own kind of
  visit; instead, it should be a marker layered on top of the student's
  one, ordinary, already-existing visit.
- **Forgetting to end the session on time is harmless by design.** Because
  credit is clamped to the session's own time window no matter how long
  the toggle stays on, a mentor does not need to worry about a forgotten
  toggle inflating anyone's hours.
- **A toggle with no matching sign-in earns nothing until the sign-in
  exists.** This is recoverable: if the sign-in gets added or corrected
  afterward, the mentoring credit can be worked out again from the
  corrected record.
- **While a device is set up for this kind of session, tapping a tile on
  its wall always means toggling mentoring, never a normal sign-out
  action.** A team building this should keep the two clearly separate:
  a device dedicated to marking mentoring should not also be used to sign
  people in or out of the meeting itself.
- A trial run using made-up test IDs works exactly the same way as a real
  session, so a mentor can practice the whole flow before doing it for
  real, the same idea as [practice-mode.md](practice-mode.md).

## What it needs to remember

For each mentoring session: its time window and whether it is still
running. For each student, for each time they were toggled: when they
started being marked as mentoring and when they stopped (if they have).
None of this touches or duplicates their ordinary attendance record.

## What the screen looks like

Two sentences: on the wall, a currently-mentoring student's tile gets a
bold ring and a small "mentoring" label; a simpler, phone-friendly page
elsewhere lists currently signed-in students with a single tap to toggle
each one.

```
+--------------------------------------------------+
|  [ pic ]        [ pic ]        [ pic ]            |
|  M. CURIE       A. LOVELACE    R. FRANKLIN         |
|  (mentoring)                                       |
+--------------------------------------------------+
```

## How to check it works

- [ ] Start a mentoring session and toggle a signed-in student: their tile
      gains the mentoring ring, and their ordinary sign-in status is
      unaffected.
- [ ] Toggle that same student off: the ring disappears, and their
      ordinary visit is still exactly as it was.
- [ ] Toggle a student who is not currently signed in: the toggle should
      succeed but come with a clear warning that no credit will apply
      until they sign in.
- [ ] Let a mentoring session's time window pass while a student is still
      toggled on: confirm their credited mentoring time stops at the end
      of the window rather than continuing to grow.
- [ ] Run a full toggle session using made-up test IDs (practice mode):
      confirm none of it affects any real student's mentoring hours.

## Related

- [event-attendance.md](event-attendance.md): the heavier-weight tool for
  when an ENTIRE session is a separate event, not a normal meeting
- [roster-wall.md](roster-wall.md): where the mentoring ring appears
- [counting-hours.md](counting-hours.md): how the overlap of toggle time,
  session window, and attendance turns into credited hours
