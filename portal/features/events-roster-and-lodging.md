# Event roster and lodging

**Who uses it:** mentors and admins (manage it), students and parent/mentor
travelers (see their own entries)
**Part of:** Team Portal
**Builds on:** nothing

## Why it exists

A competition or travel event needs to track two different groups of people:
the students attending, and the adults traveling with them (mentors and parent
volunteers, often called chaperones). The team previously tracked this in
spreadsheets that had to be manually kept in sync with hotel bookings and
permission paperwork. This feature gives every event one roster mentors can
edit directly in the portal, plus a self-service way for students to pick their
own hotel room once rooms are assigned.

## What it does

- A mentor creates an event and adds students to it one at a time or in bulk
  from the full roster.
- A mentor separately adds adult travelers: other mentors, or parent
  volunteers. The list automatically sorts mentors and parents into two
  sections based on their account type.
- Each student on the roster can be flagged as needing medication tracked at
  the event.
- For overnight events, a mentor sets how many rooms are available for each
  gender group and the maximum people per room.
- Students self-assign into an open room from their own dashboard. The system
  suggests rooms matching the student's recorded gender, but a student outside
  that grouping can join any room.
- A room fills up and stops accepting more students automatically; students
  see which rooms still have space.
- A mentor can view and adjust any room assignment directly if a student needs
  to be moved.
- An admin can export the whole event roster (students, their guardians'
  contact details, and every adult traveler) as a spreadsheet, for use outside
  the portal (for example, printing a check-in sheet).

## How it flows

1. A mentor creates the event and adds the traveling students, either
   individually or by importing an already-approved list (see
   [events-sign-ups.md](events-sign-ups.md) for how that list gets built).
2. A mentor adds adult travelers separately, searching the account list.
3. If the event needs hotel rooms, a mentor sets the room counts and capacity.
4. Students open their own dashboard, see the event, and pick an open room. If
   a room fills while they are choosing, they are told to pick a different one.
5. A mentor can review all assignments at any time and move a student manually
   if two friends want to swap, or if a room needs rebalancing.
6. Before departure, an admin downloads the full roster export to hand out or
   double check headcounts.

## Rules and edge cases

- **Students and adult travelers are two separate lists.** A parent chaperone
  is not a "student," even though they attend the same event; volunteer adults
  and staff mentors are told apart only by looking at what kind of account they
  have, not by a separate flag someone has to set.
- **A room can never exceed its capacity.** The self-assignment action fails
  cleanly (with a clear message) if two people click the last spot at nearly
  the same moment; one of them succeeds and the other sees the room is full.
- **Gender grouping is a suggestion, not an enforced rule.** The room picker
  only prioritizes which rooms it shows first; nothing blocks joining a
  different group's room if that fits the family's situation.
- **The full roster export (with guardian contact details) is limited to the
  most trusted admin role**, because a single file bundles contact information
  for students, their guardians, and every adult on the trip.
- A student with no linked guardian account still appears on the export, just
  with blank contact columns; that usually means a parent account was never
  connected and is worth following up on separately.
- Removing a student from the event roster does not delete their existing room
  assignment automatically; a mentor should double-check lodging after removing
  anyone.

## What it needs to remember

For each event: which students are attending, and whether each one needs
medication tracked. Which adults (mentors and parent volunteers) are traveling,
with a display name for each. For overnight events: how many rooms exist per
gender grouping, the room size limit, and which student is in which room.

## What the screen looks like

The admin event page has a Team tab listing every traveler in two sections,
plus a hotel rooming tab for overnight events.

```
+--------------------------------------------------+
| Event: Regional Competition        [Export Roster]|
+--------------------------------------------------+
| Students (24)              [+ Add students]       |
|  Name              Meds?   [Remove]                |
|  Name              -       [Remove]                |
+--------------------------------------------------+
| Mentors (3)   Parent Volunteers (5)  [+ Add]       |
+--------------------------------------------------+
| Hotel Rooms: Boys (3) Girls (3), cap 4 per room    |
|  Room 101: [name] [name] [name]        [Edit]      |
+--------------------------------------------------+
```

## How to check it works

- [ ] Add a student and an adult volunteer to an event and confirm they appear
      in the correct separate sections.
- [ ] As a student, join a hotel room, then confirm a second student cannot
      join once the room reaches its capacity.
- [ ] Export the roster and confirm it includes guardian contact columns.
- [ ] As a student without the most trusted admin role, confirm the roster
      export option is not available.

## Related

- [events-travel-checklist.md](events-travel-checklist.md)
- [events-sign-ups.md](events-sign-ups.md)
- [../data-model.md](../data-model.md)
