# Attendance Kiosk: who can see and do what

This tool works differently from most of the others in this collection: it
is not something people log into from home. It runs on a small number of
devices the team has physically set up (a "kiosk"), and almost everything
on it is available to anyone standing in front of one, by design: a shared
attendance screen has to work for a student who has never seen it before.
The team's separate membership system (referred to below as "the portal")
is where the administrative side of this tool actually lives.

## Roles

- **Anyone with a known badge or ID number.** Students, mentors, alumni,
  and outside visitors the team has given a number to. This is
  deliberately not restricted to students: the whole point of a shared
  wall is that everyone in the room uses the same screen.
- **Staff at the kiosk.** Any mentor (or, per the team's own choice,
  possibly a trusted student) who has briefly unlocked the stronger
  actions on a shared kiosk. This is not a login and does not identify a
  specific individual; see "Staff unlock" below.
- **Portal admin.** A mentor or admin working from the team's membership
  system, away from the kiosk. This is where badge numbers get mapped to
  names, events get created, photos get approved, and paired devices get
  reviewed.

## Capability by role

| Capability | Anyone with a badge number | Staff at the kiosk | Portal admin |
|---|---|---|---|
| Sign yourself in or out at the wall | Yes | Yes | No (kiosk-only action) |
| See who is currently signed in | Yes (on the shared screen) | Yes | Yes (a simple list, from the portal) |
| Sign someone else out, or clear a stranded visit | No | Yes, after a brief unlock | No |
| Switch a device into practice mode or point it at an event | No | Yes, after a brief unlock | No (events are created here, not started here) |
| Toggle who is mentoring during a normal meeting | No | Yes, after a brief unlock (or a student tapping their own tile once a session is running) | No |
| Add or fix a badge number's name, kind of person, or photo | No | No | Yes |
| Approve a submitted photo | No | No | Yes |
| Create or edit a special event and its hours category | No | No | Yes |
| Review and credit event or mentoring hours | No | No | Yes |
| Review the list of paired devices and remove one | No | No | Yes |
| Change the shared staff phrase | No | No | Yes |

## Staff unlock

A handful of actions on the shared kiosk screen (clearing someone's visit,
bulk end-of-meeting actions, switching modes) are gated behind a brief
unlock: a mentor or authorized staff member enters a short phrase only
staff know, which unlocks those actions for a little while before it wears
off on its own. The unlock does not identify which specific person entered
it; it exists to stop a casual prank on a shared screen, not to serve as a
personal login. (This document describes that pattern only. How the
unlock itself is implemented, stored, or rotated is intentionally left out
of this collection.)

## Device pairing

Before a kiosk can be used at all, a mentor pairs it once: they complete a
short one-time setup on that specific device, after which it stays
recognized and usable on its own, with no further sign-in needed for
ordinary scanning. A mentor can review the list of currently paired
devices from the portal at any time, see roughly when each one was last
used, and remove (revoke) any device immediately, for example if a laptop
used as a backup kiosk is lost or retired; a removed device has to be
paired again before it can be used. (Again, this is the pattern only; the
exact pairing mechanism is intentionally left out.)

## Rules behind this

- **A person's identity at the wall is never proven, only recorded.**
  Scanning a badge number records a visit for whoever that number is
  mapped to; it does not verify that the person scanning is actually them.
  This tool's threat model assumes people are generally honest, not that
  every scan needs to be cryptographically proven.
- **Staff-level actions are gated by a shared unlock, not by an
  individual staff login**, on purpose: the whole point of a kiosk is that
  many different mentors use the exact same physical screen, often without
  time to log into a personal account mid-meeting.
- **Nothing on the kiosk itself ever shows a full name, a personal page,
  or a deep link into anyone's private information.** Every name shown is
  shortened, and no tile links anywhere. This is a shared, always-visible
  screen, and it is treated that way everywhere in the design.
- **The portal is the only place administrative changes happen**: mapping
  a badge number, approving a photo, creating an event, reviewing hours,
  or managing paired devices. None of that is done at the kiosk itself,
  which keeps the shop-floor screen simple and low-risk to leave running
  unattended.
