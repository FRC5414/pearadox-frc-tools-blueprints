# Pods: picking a seat, and the staff board

**Who uses it:** students (pick), mentors (see the board), admins and designated staff (set up and place), pod mentors
**Part of:** Team Portal
**Builds on:** accounts-roles-and-permissions.md, requirements-deadline-holds.md

## Why it exists

A pod is a small group that owns one part of the robot for the whole season: one robot, or a support robot, or a non-robot team such as media or business. Students used to pick pods on a shared sheet where seats ran out silently, two people could take the last seat, and mentors rebuilt the picture by hand. This feature gives each student a phone-friendly pick page, gives staff one board that shows every pod at a glance, and enforces the seat rules in the database so a race cannot overfill a pod.

## What it does

- A student picks exactly one **primary** seat (a role in a pod or a team) and may add one **secondary** where they would help. A secondary uses no seat.
- Each pod has roles (design, fabrication, programming, electrical, operations). In design, fabrication and programming a pod has **experienced seats** and **learner seats**. Staff mark which students are experienced, and the system picks the seat type, never the student.
- When the seat a student would take is full, the primary option is off and says why. The secondary stays open with no limit.
- Support robots are for first-year students only. Competition robots and non-robot teams are open to everyone.
- If a pick differs from the role a student gave at registration, the page asks for a clear yes before saving.
- Three tick boxes ("willing to cover operations", "willing to cover electrical", "interested in pod lead") commit the student to nothing. They are a menu for mentors.
- Staff place students directly, add a student to an extra pod on top of their normal picks (an early-season starter robot, say), and place a student over a seat count when needed. A student placed by staff can still change their own pick while sign-up is open, and the staff member who placed them is told.
- A board shows roles down and pods across with one chip per seat (experienced or learner, the student's name, a star for the lead, a chip for double duty, a chip for helping), open seats dashed, and a list of who has not signed up.
- Plain-rule suggestions appear on the board: a pod with an open experienced seat lists experienced students with no seat; a pod with no lead lists candidates who said they were interested; a pod missing electrical or operations coverage lists students who offered. Nothing is applied without a click.
- Admins get a feed of changes (anyone who moved after a first pick, extra-pod changes, timeline edits) with a count in the staff menu, and a "moved themselves" card for placements a student undid.

## How it flows

1. Staff set up the season on a setup page with four tabs: students (experience marks, placements), pods and seats, mentors per pod, and a release switch.
2. Until staff press release, students see nothing about pods at all, so setup can be half done.
3. Once released and the sign-up window is open, a student opens the pick page, sees what they registered for, picks, and saves. A held student sees a locked card explaining what is overdue.
4. If two students race for the last seat, the first save wins. The other sees "that seat was just taken" and keeps everything else they had chosen.
5. After the window closes, only staff move people. A student who holds a seat sees their pod, pod mates by first name and last initial, their mentor and any job on their home page.

## Rules and edge cases

- **One primary, at most one secondary, never a secondary without a primary.** The database holds this for every writer, hand-run scripts included, so no screen can break it. Staff cannot override it.
- **Seat counts are enforced by the database too.** The app can explain a refusal, but the last seat is decided by a database function so two saves at once cannot both win.
- **Staff overrides are narrow:** the sign-up window, the first-year-only rule for support robots, and placing someone over a seat count (which shows as "3 of 2"). A seat type with no seat at all stays closed.
- **Jobs are given, not picked.** Double duty and pod lead are assigned by an admin, a staff member with the pods ability, or that pod's own assigned mentor, for that pod only.
- **A held student keeps their seat; an inactive student frees it.**
- **Who sees what is a table the team approved.** Students see first names and last initials of pod mates only. Committee members and parents see no pods at all, even with the ability granted. Anything that would show more goes back to the team to decide.
- **Rights are rebuilt on every request** from the viewer's role, abilities and mentor assignments, so a request names ids and a choice and nothing else.
- **Setup saves instantly.** There is no save button: each change shows at once and is sent in order in the background. A change that would end a lead, go over a count or remove someone from every pod asks inline first.
- **Fail soft:** before the database pieces exist, the pages say pods are not set up instead of crashing.
- A name here is the student's preferred first name, falling back to the legal one.

## What it needs to remember

Per season: the pods and teams, their kind (competition robot, support robot, non-robot team), seat counts per role and seat type, which mentors belong to which pod, whether pods are released, and the sign-up window. Per student: experience marks, one primary, at most one secondary, the three tick boxes, any job staff gave, and any extra pods. A log of every pick, move and job change records who did it, so the admin feed and the "moved themselves" card can be built.

## What the screen looks like

The student page is a single phone-width column: what you registered for, your two slots, then a card per pod with seats showing open or full. The board is a wide grid.

```
+------------------------------------------------------------+
| Pods   signed up 52 of 60   open primary seats 9            |
+------------------------------------------------------------+
| Role        | Pod A            | Pod B           | Team X   |
| Design      | [EXP] A. Turing* | [LRN] open ---- |          |
| Fabrication | [EXP] G. Hopper  | [EXP] open ---- |          |
| Electrical  | [DBL] L. Pauling | ...                        |
+------------------------------------------------------------+
| Not signed up: ...                          [Copy names]    |
+------------------------------------------------------------+
```

## How to check it works

- [ ] Before release, a student sees nothing about pods; after release they see the pick page.
- [ ] Fill a seat, then try to take it with a second student: the second sees the "just taken" message and loses nothing else.
- [ ] A veteran cannot pick a support robot as primary or secondary.
- [ ] A student who changes a staff placement triggers a notice to the person who placed them.
- [ ] Negative check: a parent and a committee member never see pods, and a mentor not assigned to a pod cannot give its lead.

## Related

- pods-build-timeline.md: the planning chart beneath the board.
- requirements-deadline-holds.md: why held students see a locked card.
- accounts-roles-and-permissions.md
