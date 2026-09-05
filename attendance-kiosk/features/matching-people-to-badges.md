# Matching a badge number to a real person

**Who uses it:** admins (mapping), everyone else (the result: a name on the
wall instead of a bare number)
**Part of:** Attendance Kiosk
**Builds on:** [scan-in-and-out.md](scan-in-and-out.md)

## Why it exists

The kiosk only ever receives a raw badge or ID number when someone scans
in. If the team already has a separate membership system (a portal, a
spreadsheet, a roster app), those numbers will almost never already match
whatever that system calls each person internally, and mentors, alumni, and
outside visitors usually are not in that system at all. Without a mapping
step, the wall would show bare numbers instead of names, which defeats the
point of a shared attendance screen. This feature is that mapping: a small,
admin-editable list that turns a scanned number into a display name, a
"kind of person," and (for members who have one) a link back to their
account in the team's other systems.

## What it does

- Keeps one list, per known badge number, of: a display name, whether that
  person is a student, a mentor, an alumnus, or an outside visitor, an
  optional link to their account in the team's membership system, and an
  optional approved photo.
- Automatically links a member's badge number to their account when the
  numbers match, without an admin having to type anything in for them.
- When a student's real name changes or their profile photo is approved
  elsewhere in the team's systems, this list updates itself to match,
  usually within moments.
- When somebody scans in with a number nobody has mapped yet, the system
  creates a placeholder entry automatically (linked to their account if it
  can find one, otherwise a blank stub) rather than losing the scan or
  refusing it outright.
- Flags any entry that still has no usable name as "needs attention," so
  an admin has a short, focused list to work through instead of scanning
  the whole roster for gaps.
- Gives an admin a simple screen to add mentors, alumni, and visitors by
  hand (since they usually are not in the automatic membership match), fix
  a wrong name or photo, or mark someone inactive.

## How it flows

1. A member's number is usually mapped automatically the moment their
   membership record exists, before they ever scan in for the first time.
2. A mentor, alumnus, or visitor who is not in the automatic match gets
   added by an admin ahead of time, from the admin mapping screen: badge
   number, name, and what kind of person they are.
3. If someone scans a number nobody expected, the system does not throw it
   away. If it can match that number to a known account it fills in the
   name automatically; if it cannot, it creates a blank, flagged stub so
   the visit is not lost and an admin can fill in the name later.
4. An admin periodically checks the "needs attention" list and fills in
   any names still missing, most often for a brand-new member who scanned
   in before their account was fully set up.
5. Once a name is filled in (automatically or by an admin), it appears on
   the wall and in every report going forward; past visits under that
   number update to show the same name.

## Rules and edge cases

- **A member's own account is always the better source for their name.** If
  a student updates their name in the team's membership system, that
  update should win over anything an admin previously typed by hand for
  them. Admin-typed names only really matter for mentors, alumni, and
  visitors, who do not have that kind of account to pull from.
- **A brand-new member who has not finished setting up their account yet
  will show up nameless and flagged for a little while.** That is expected,
  not a bug: their name has not been recorded anywhere yet. It fixes itself
  the moment they finish setting up.
- **A badge number that changes (for example, a corrected ID) leaves the
  old number's history behind as a separate-looking person**, since past
  visits still point at the old number. A clean fix needs a deliberate
  "merge histories" action; without one, this looks like a duplicate person
  on the mapping screen until an admin manually explains the situation.
  Worth building before it happens often.
- **Unrecognized numbers are refused at sign-in, not silently accepted.**
  See [scan-in-and-out.md](scan-in-and-out.md): a number with no match at
  all cannot start a new visit, so a random typo cannot quietly create a
  brand-new "person" with a nameless flag every time.
- The kind of person (student, mentor, alumnus, visitor) decides which
  wall panel someone shows up in and, in other features, whether certain
  actions are available to them at all.

## What it needs to remember

For each badge number that has ever scanned in: a display name (which may
be blank for a short while), what kind of person they are, whether they
still need an admin's attention, an optional link to their account
elsewhere in the team's systems, an optional approved photo, and whether
they are still active.

## What the screen looks like

The admin-facing mapping screen lives in the team's membership system, not
on the kiosk itself. Two sentences: a table of every known badge number,
with anything still unnamed pinned to the top, and an inline editor for
name, kind of person, linked account, and active status.

```
+--------------------------------------------------+
| Kiosk Identities                 [ + Add person ] |
+--------------------------------------------------+
| ! NEEDS NAME   #40213    (unnamed)      [ Edit ]  |
+--------------------------------------------------+
|   M. CURIE     #10042    student  [linked] [Edit] |
|   A. LOVELACE  #900002   mentor           [Edit]  |
+--------------------------------------------------+
```

## How to check it works

- [ ] Have a known member scan in for the first time: their name and photo
      (if any) appear on the wall without an admin doing anything.
- [ ] Scan a completely new, never-seen-before number: the visit is
      recorded (not lost), the person shows up as an unnamed, flagged entry
      on the wall, and the admin mapping screen shows it under "needs
      attention."
- [ ] From the admin screen, add a mentor by hand with a name and a badge
      number: that number can now sign in and shows the mentor's name and
      panel on the wall.
- [ ] Edit an admin-typed name for someone who also has their own account,
      then have that person update their own name: the person's own update
      should win.
- [ ] Try to sign in with an ID that has never been added anywhere: it
      should be refused (see [scan-in-and-out.md](scan-in-and-out.md)), not
      silently create a new unnamed person.

## Related

- [scan-in-and-out.md](scan-in-and-out.md): where a badge number first
  shows up
- [roster-wall.md](roster-wall.md): where the resulting name and photo are
  displayed
- [../data-model.md](../data-model.md): how a person identity relates to a
  visit record
