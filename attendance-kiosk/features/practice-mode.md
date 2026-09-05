# Practice mode

**Who uses it:** mentors, briefly unlocked
**Part of:** Attendance Kiosk
**Builds on:** [scan-in-and-out.md](scan-in-and-out.md)

## Why it exists

Anyone testing, demoing, or troubleshooting a live attendance kiosk needs
to actually scan things to see whether it works, but doing that on the real
system would pollute a real day's attendance with made-up visits. Practice
mode is a switch that turns a kiosk into a full working copy of itself that
writes to a completely separate pile of records, so a mentor can scan a
made-up ID, show a new volunteer how the wall works, or check that a fix
actually fixed something, without touching a single real attendance
record.

## What it does

- A staff member can switch a kiosk into practice mode, and back out of it,
  behind the same brief unlock used elsewhere (see
  [roles-and-access.md](../roles-and-access.md)).
- While it is on, a loud, impossible-to-miss banner stays on screen the
  whole time, so nobody mistakes practice scans for real attendance, or
  forgets the mode is on.
- Every scan behaves exactly like normal (sign in, sign out, the
  unrecognized-number popup, duration flags, all of it), but is saved to a
  completely separate practice pile instead of the real one.
- A kiosk in practice mode only ever shows its own practice wall and
  practice day-list, never mixing in real visits, and a normal kiosk never
  shows practice visits either. The two never overlap on screen.
- Made-up ID numbers that would normally be refused (see
  [scan-in-and-out.md](scan-in-and-out.md)) are allowed to scan while in
  practice mode, since testing with fake numbers is the whole point.
- Practice visits are kept for a little while (long enough to notice and
  fix a mistake, like accidentally leaving practice mode on during a real
  meeting) and then cleaned up automatically, rather than piling up
  forever.
- A kiosk cannot be in practice mode and pointed at a special event at the
  same time; the two are mutually exclusive on any one device.

## How it flows

1. A mentor wants to test the kiosk or show someone how it works, without
   affecting real attendance.
2. They switch the device into practice mode using the staff unlock; a
   bright banner appears immediately and stays up the whole time.
3. Scans behave completely normally from the tester's point of view, but
   everything written goes to the separate practice pile.
4. When done, the mentor switches practice mode back off using the same
   unlock; the banner disappears and the kiosk returns to writing real
   attendance.
5. Practice visits age out and clean themselves up automatically after a
   while; nobody has to remember to delete them.

## Rules and edge cases

- **Practice visits never count toward anyone's hours, ever**, no matter
  what rules the counting system uses (see
  [counting-hours.md](counting-hours.md)). This is a hard rule, not a
  default that could accidentally be turned off.
- **If real attendance accidentally gets scanned while practice mode is
  left on, the mistake is recoverable for a while**, since practice visits
  are not deleted immediately. A day wrongly scanned as practice can be
  fixed by hand within that window; after it, the practice visits from
  that day are gone for good. This is a deliberate tradeoff: it turns "an
  entire meeting's attendance is unrecoverable" into "an admin has a few
  days to notice and fix it."
- **Whether practice mode is on lives on the device itself, on the
  server**, not just in the browser tab, so it survives a page reload and
  cannot be spoofed by a clever guest simply by editing something in their
  own browser.
- **Every screen that reads visits (the wall, the day's list) is aware of
  which pile it should be reading from.** A team building this should
  treat "which pile am I reading" as a single, consistently applied rule,
  not something each screen decides separately, or a bug will eventually
  leak practice data onto a real wall or vice versa.

## What it needs to remember

Which pile (real or practice) each device is currently pointed at, and,
for every visit, which pile it belongs to. Nothing else is different from
an ordinary visit record.

## What the screen looks like

Two sentences: a full-width, unmissable colored banner sits above
everything else on the kiosk while practice mode is active, and a small
toggle button elsewhere on screen turns it on or off.

```
+--------------------------------------------------+
|   TEST MODE: scans are practice, not attendance   |
+--------------------------------------------------+
| ... the normal kiosk screen underneath ...         |
+--------------------------------------------------+
```

## How to check it works

- [ ] Turn on practice mode: the banner appears immediately, and stays
      visible for as long as the mode is on.
- [ ] Scan a made-up ID while in practice mode: it succeeds and shows up
      on the practice wall, even though the same made-up ID would be
      refused on a normal kiosk.
- [ ] Turn practice mode off, then check the real wall and day's list: no
      practice visits appear anywhere in them.
- [ ] Confirm a student's real hours total is unaffected by anything
      scanned during a practice-mode session, no matter how normal those
      scans looked at the time.
- [ ] Try switching a device into practice mode while it is pointed at a
      special event (see [event-attendance.md](event-attendance.md)): it
      should refuse, since the two modes cannot run on the same device at
      once.

## Related

- [scan-in-and-out.md](scan-in-and-out.md): the normal behavior practice
  mode mirrors exactly
- [roles-and-access.md](../roles-and-access.md): the staff unlock pattern
  that gates turning this on or off
- [counting-hours.md](counting-hours.md): why practice visits are excluded
