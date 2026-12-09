# Mentoring overlay and sign-up badges at the kiosk

**Who uses it:** admins (set up events), mentors (toggle on a phone), students (see their own badge)
**Part of:** Team Portal
**Builds on:** staff-kiosk-admin.md, hours-tigers-and-mentoring.md, events-sign-ups.md

## Why it exists

During a regular build meeting some students spend part of their time mentoring younger students. Their regular meeting hours must stay exactly as they are, but the mentoring time should also count toward a separate requirement. Separate attendance for the mentoring would double-count or lose time, so mentoring is laid over normal attendance as intervals.

## What it does

- A special event can be created in **overlay** mode. Students keep their ordinary sign-in records, and mentoring credit is added as start and stop intervals on top.
- At the kiosk, a device pointed at an overlay event toggles a student's mentoring state on a scan or a tap. On the wall, whoever is currently mentoring is ringed.
- Every other kiosk shows who is mentoring right now in a quiet strip, read-only, so a student can confirm they are clocked in without walking to the mentoring kiosk.
- A phone-friendly board lets a mentor tap to start or stop mentoring for anyone signed in, and warns about students mentoring without an open sign-in.
- A **trial lane** lets the team rehearse with test scans. Test intervals never count toward anything and never cross into the real lane.
- On an overlay kiosk, students on the sign-up list for a session dated today carry a small badge: filled "signed up" (holds a spot, still needs hours), "helper" (holds a spot, hours already met) and hollow "interested" (no spot yet). The header counts each kind.
- A daily job re-pushes badges so they repair themselves.

## How it flows

1. An admin creates an overlay event with a date and a credit window, then points a kiosk at it.
2. Students sign in normally for the meeting.
3. A mentor or a kiosk toggles mentoring on and off during the session.
4. After the event, an admin previews and sends the computed hours to the hours review queue. A student may ask for a correction to the logged times, and a reviewer compares logged versus requested.

## Rules and edge cases

- **Credit equals mentoring time, within the credit window, within the student's own attendance.** A toggle without a sign-in earns nothing until the sign-in exists, an open interval ends at the window's end, and test intervals never count. So forgetting to end the event cannot give extra hours.
- **Overlay devices cannot change attendance.** The server enforces it, not the screen.
- **Badges are display only.** They never filter anyone out, and walk-ups remain toggleable. The kiosk never reads the sign-up tables itself; the portal pushes a small summary per student, and old dates silence themselves.
- **"Helper" is one shared definition,** used by the sign-up roster and the badge, so they cannot disagree.
- **A resend of hours never clobbers a student's request** and never removes a row a reviewer already used.
- **A student's change request** is a proposed start and end plus a reason on a pending mentoring kiosk row, one at a time. Hours are computed from the times with the same rounding as the kiosk, not typed.

## What it needs to remember

Per overlay event: its mode, credit window and lifecycle. Per student: mentoring intervals with a source (kiosk or phone) and a lane (real or test), and the pushed badge summary for the day.

## What the screen looks like

```
+------------------------------------------------------------+
| Mentoring board (phone)      Event: Pipeline meeting        |
| [ ] Ada Lovelace    signed in   [Start]                     |
| [x] Grace Hopper    mentoring   [Stop]   (since 4:10 PM)     |
| ! Nikola T. mentoring but not signed in at the kiosk         |
+------------------------------------------------------------+
```

## How to check it works

- [ ] Toggle a signed-in student on, then off, and confirm credited time equals the interval within the window.
- [ ] Toggle a student with no sign-in and confirm the warning and zero credit.
- [ ] Run a test-lane toggle and confirm it never appears in the real lane or in hours.
- [ ] Negative check: an overlay kiosk cannot sign a student in or out of regular attendance.

## Related

- staff-kiosk-admin.md, hours-tigers-and-mentoring.md, events-sign-ups.md
