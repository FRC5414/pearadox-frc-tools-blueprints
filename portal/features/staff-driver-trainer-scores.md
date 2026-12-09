# Driver Trainer score boards

**Who uses it:** students (their own best runs), staff with roster access (the boards)
**Part of:** Team Portal
**Builds on:** accounts-sign-in.md (the shared sign-in), accounts-tools-page.md

## Why it exists

The team has a separate browser game that trains drivers on timed drills with a controller. Practice only motivates if the results are saved, comparable and fair. This feature lets a signed-in student's timed runs be saved to the portal, scored by one rule on the server (never trusting the browser), and ranked on boards mentors can read. It also tells the trainer whether the person is a student, so the trainer can unlock drills one step at a time.

## What it does

- A signed-in student or staff member can have each two-minute timed run saved from the trainer. The trainer asks the portal for a one-time start slip when the run begins and returns it with the splits and hits when it ends.
- The portal computes the score itself from the raw splits and hits: the number of completed units, reduced by time penalties for wall touches, cone hits and tape crossings. A score the browser sends is ignored.
- There are separate boards for each drill option (for example shuttle runs with a vertical or horizontal route), so scores never compare across different distances.
- A mentor page ranks drivers per board by the average of their top three runs, or by best run, or by fastest single unit, with a clear tie-break. Only drivers with at least three runs are ranked; others are listed after them.
- Rows can be opened to show a driver's top three runs on a shared run card, and staff can include or exclude staff drivers and change the since-date.
- Students see only their own top three per board on a page of their own, with no rank shown.
- The trainer asks the portal whether the visitor is a student; if so it locks later drills until earlier ones reach a target score, as a nudge in a static page, never enforced by the portal.

## How it flows

1. A student signs in on the trainer and turns saving on.
2. A timed run starts: the portal issues a start slip. At two minutes the trainer posts the splits and hits.
3. The portal checks the slip, scores the run, stores it and answers with the run and the driver's top three.
4. Staff open the boards later to see who is practicing and how they rank.

## Rules and edge cases

- **The start slip is single use and not a session.** It is bound to the person, the board and the clock, must be at least about two minutes old and not too old, and can never be used to sign in anywhere.
- **Plausibility floors.** Each board has a fastest believable unit time derived from the trainer's own ideal driver. A run faster than that is refused, and a run just above it is saved with a "near the cap" flag so a mentor knows to look.
- **The trainer is on a different address of the team domain,** so the portal answers its cross-origin calls from an exact allowed list, never with a wildcard. Because sibling addresses share the sign-in cookie, a save also checks where the request came from.
- **Writes re-apply the usual blocks:** parents cannot save, unverified accounts cannot save, view-as and demo mode cannot save.
- **Signing out from the trainer signs the person out of the whole portal** on that computer, and the trainer says so.
- **Who is listed:** active students and, optionally, staff. A name that does not resolve shows a neutral placeholder, never a login that holds a student number.
- **The ladder fails open.** If the student flag disappears, all drills open; nobody is locked out.

## What it needs to remember

For each saved run: the driver, the board, whether it used cones or tape, the units finished, wall hits, cone hits, tape crossings, penalty seconds, the score, the fastest unit, whether it is near the cap, the one-time slip id and the time.

## What the screen looks like

```
+--------------------------------------------------------------+
| Driver scores   Drill: [Shuttle][Circles][Figure 8][S-curve]  |
| Board: (vertical) (horizontal)  Rank by: [Top 3 average v]    |
| Since: [season start] [All time]  [ ] Include staff          |
+--------------------------------------------------------------+
| # | Driver        | Top-3 avg | Best | Fastest unit | Runs     |
| 1 | A. Lovelace   | 37.2      | 38.0 | 2.9 s        | 8        |
| - | G. Hopper     | (under 3 runs)                           |
+--------------------------------------------------------------+
```

## How to check it works

- [ ] Save a run as a student and confirm it appears on the mentor board only after three runs for ranking.
- [ ] Try to post a run with an impossibly fast split and confirm it is refused.
- [ ] Post the same slip twice and confirm the second is refused.
- [ ] Negative check: a student never sees another student's runs or any rank, and a parent cannot save.

## Related

- accounts-tools-page.md: the trainer's card.
- accounts-view-as.md: view-as reads the student page but cannot save.
