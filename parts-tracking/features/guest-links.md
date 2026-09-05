# Guest links for teams we help

**Who uses it:** an outside team the group assists (guest); staff create links and review requests
**Part of:** Parts Tracker
**Builds on:** [submit-a-part.md](submit-a-part.md), [shop-queue.md](shop-queue.md)

## Why it exists

This team sometimes machines parts for other, smaller teams it mentors. That
used to happen entirely by hand: a file arrives however it arrives, someone
re-enters it, and the other team has no way to check in. This feature gives
an assisted team a single link that lets them ask for parts and see how busy
the shop is, without ever creating them an account in the team's own
systems.

## What it does

- A staff member creates a link for a specific outside team (its number and
  name), good for a set number of days.
- The link itself is the only thing the outside team needs; there is no
  separate password or account to set up or lose.
- Opening the link shows that team's own past requests and their current
  state, a form to ask for a new part, and a plain count of how many parts
  are currently active in the whole shop (not a wait-time estimate or a
  queue position, just an honest number).
- A request needs a part name in the outside team's own words, a quantity,
  and a drawing file; material, thickness, and notes are optional.
- A submitted request sits in a "waiting for review" state and is invisible
  to the shop's own queue, counts, and everything else until a staff member
  looks at it.
- Staff either accept a request, which gives it a normal shop routing and
  puts it into the real queue, or decline it with a short reason, which the
  outside team can then see on their own link.
- Once accepted, the part behaves like any other part in the shop, just
  carrying a small badge showing it came from a guest team.
- Staff can pause new requests entirely, for example when the shop is too
  backed up to take outside work, and revoke a link at any time.

## How it flows

1. A staff member creates a link for an outside team and copies it, one
   time; the link is shown once and cannot be retrieved again if it is
   lost. A lost link means making a new one.
2. The outside team opens the link on their own device: no account, no
   sign-in.
3. They see their own past requests and the shop's open-parts count, and
   fill out a short form with a part name, quantity, and drawing file.
4. Staff see the new request waiting for review, and accept it, choosing
   its shop routing, or decline it with a reason.
5. The outside team can revisit their link at any time to see what
   changed: accepted, declined with a reason, or still waiting.

## Rules and edge cases

- **The link itself is the whole credential.** There is no separate
  password, no account, and nothing is ever stored in the outside team's
  browser; anyone holding the link can act as that team until it is
  revoked or expires. This is deliberately simple and is bounded by short
  expiry windows, small per-link limits, and one-click revoke, rather than
  by password strength.
- A request has NO shop steps at all until it is accepted; this is what
  keeps it out of the everyday queue, its counts, and every filter
  automatically, with no separate "hide guest requests" logic needed
  anywhere else.
- The outside team can see which shop step an accepted request is currently
  on, but never the whole planned routing, and never anything about who on
  the team is working it.
- An outside team can never see another outside team's requests, any staff
  member's name, or any information beyond their own link's own requests.
- A request can be edited, or have its files replaced, only while it is
  still waiting for review; once accepted, further changes go through
  staff.
- Declining a request always includes a short, chosen reason (capacity, an
  issue with the file, a material problem, or something else), so declining
  never requires composing a message from scratch, and the outside team
  always sees why.
- Each link has its own small limits, such as how much file storage it can
  use and how many open requests it can have at once, so one link cannot
  use up shared resources meant for everyone; a staff member can raise a
  limit for a specific link if a particular team needs more room.
- No email address or other contact detail is collected from an outside
  team, on purpose: nothing here sends a notification, so there is no
  reason to hold onto contact information nobody will use.
- No numeric time estimate, queue position, or promised delivery date is
  ever shown, on purpose: a number that turns out wrong is worse than an
  honest raw count with no promise attached.

## What it needs to remember

For each guest link: which outside team it belongs to (their number and
name, and an optional short note), when it was created and by whom, when it
expires, whether it has been revoked, its storage and open-request limits,
and when it was last used. For each request made through a link: the
outside team's own words for what they are asking for, the files they
attached, whether it is waiting, accepted, or declined (and, if declined,
the reason), and once accepted, which staff member reviewed it and when.

## What the screen looks like

The guest's own view:

```
+--------------------------------------------------+
| Pearadox Parts, guest access                       |
+--------------------------------------------------+
| Our shop currently has 14 parts in progress        |
| (this is a count, not a wait time)                 |
+--------------------------------------------------+
| Ask for a part: [name] [qty] [material] [DXF file] |
+--------------------------------------------------+
| Your requests:                                      |
|  Bracket, qty 2      Waiting for review             |
|  Gear plate, qty 1   In progress: Router            |
+--------------------------------------------------+
```

Staff's own view, on the page they use to manage links:

```
+--------------------------------------------------+
| Guest links                          [ + New link ]|
+--------------------------------------------------+
| Team 99999 (Example Robotics)   Active   [Revoke]  |
+--------------------------------------------------+
| Awaiting review:                                   |
|  Bracket, qty 2, Team 99999   [Accept] [Decline]   |
+--------------------------------------------------+
```

## How to check it works

- [ ] A newly created link opens directly to that team's own, empty request
      list.
- [ ] Submitting a request through the link does NOT make it appear in the
      shop's own everyday queue until a staff member accepts it.
- [ ] Accepting a request gives it a real shop routing and it now appears
      in the queue with a guest badge.
- [ ] Declining a request shows the outside team the reason on their next
      visit.
- [ ] A revoked link shows "no longer active" to anyone who still has it,
      and lets through no new requests.
- [ ] One outside team's link cannot be used to view or affect a different
      outside team's requests.

## Related

- [submit-a-part.md](submit-a-part.md)
- [shop-queue.md](shop-queue.md)
- [shared-computer-sessions.md](shared-computer-sessions.md)
- [../roles-and-access.md](../roles-and-access.md)
