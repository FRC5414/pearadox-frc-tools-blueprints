# Pit Talk: the shop vocabulary game

**Who uses it:** students and staff (playing); a subset of staff with the term-bank permission (managing terms); the public (a no-account demo)
**Part of:** Team Portal
**Builds on:** nothing; deliberately kept separate from any training or requirements feature

## Why it exists

Rookies show up not knowing the vocabulary people use around the shop, both
general terms (a type of fastener, a hand tool) and competition-specific ones
(a named piece of hardware, a rules term). A written glossary nobody reads
does not fix that. This is a quick game that makes the vocabulary familiar
through repetition, scored like a real game rather than treated as a training
requirement with a passing grade.

## What it does

- Shows one term with four possible definitions; the player taps the one they think is right
- Runs rounds with no fixed length: a round continues until the player stops it, or every term in the bank has been asked once in that round
- Adjusts difficulty automatically per topic based on how the player is doing: several answers right in a row moves them up a level in that topic, a couple wrong in a row moves them down and switches to a different topic
- Rewards points for being correct, for answering quickly, and for how hard the question was, plus a bonus for a streak of correct answers
- Reveals the correct definition immediately after a wrong guess, so a mistake is the actual teaching moment, then moves on to the next question automatically after a short pause
- Shows a leaderboard for the longest streak of correct answers and for best score per question, rather than raw score, since raw score mostly rewards playing the longest
- Offers a public, no-sign-in version anyone can play at an open house or a recruiting table, with no names or leaderboard visible on it
- Gives a subset of staff their own page to add, edit, search, sort, and retire terms, and to import or export the whole term bank as a file

## How it flows

1. A student opens the game from their dashboard. Staff have their own play page with the same game; the public reaches a separate page with no sign-in.
2. A term appears with four possible definitions.
3. The player picks one and sees the result immediately, including the correct definition either way.
4. The next question appears automatically after a short pause (a longer pause after a wrong answer, since that is the teaching moment); a skip-ahead option exists for anyone who wants to move faster.
5. The player ends the round themselves, or plays until the whole term bank has been asked once.
6. A summary shows their score, their streak, and which topics they covered. It saves to their all-time stats, except on the public version, where nothing is ever saved.

## Rules and edge cases

- Difficulty is tracked separately per topic, not as one overall level, so a player who is strong on tools but new to competition rules can get harder tool questions and easier competition questions at the same time.
- Nothing sent to a player's device before they answer reveals the correct choice; the answer key stays on the server until the moment of grading.
- The public, no-sign-in version never saves anything and never shows a leaderboard, since a leaderboard would mean showing student names on a page reachable by anyone on the internet.
- Parents cannot play the signed-in version at all. Staff can play it, but never appear on the leaderboard, which ranks students only.
- A term is never permanently deleted once it has been part of a scored round, since that would break historical score records; it is retired instead, and a round already using a retired term still finishes normally.
- Writing a good term is harder than it looks: a definition has to be different enough from every other definition in the bank that a player could not reasonably argue two of the four answer choices are both correct. Building a fair set of questions is more work than writing trivia.
- The game credits the outside sources its questions were researched from, and says plainly that the definitions have had an accuracy pass but are not guaranteed perfect, since the game's purpose is making vocabulary familiar, not serving as an official reference.

## What it needs to remember

The bank of terms, each with its topic, difficulty, and definition. Each round
in progress and its running score. Each player's per-topic skill level over
time. How many times each player has seen, and gotten right, each term, so the
game can favor showing them the ones they have not mastered yet. Best-ever
streaks and scores, for the leaderboard.

## What the screen looks like

```
+--------------------------------------------------+
| Pit Talk                     Score: 340  Streak: 4|
+--------------------------------------------------+
| What does this term mean?                          |
|  ( ) A type of fastener                             |
|  ( ) A brushless motor                              |
|  ( ) A pneumatic cylinder                           |
|  ( ) A CAD file format                              |
+--------------------------------------------------+
| Tools: typical difficulty 2 (6 asked this round)   |
+--------------------------------------------------+
```

## How to check it works

- [ ] Play a round as a student, answer a few questions, and confirm score and streak update correctly.
- [ ] Open the public demo version and confirm no sign-in prompt or leaderboard appears anywhere on it.
- [ ] As a staff member with the term-bank permission, add a new term and confirm it can come up in a round shortly after.
- [ ] Sign in as a parent account and confirm the signed-in game is not reachable (a parent should NOT be able to play the member version).

## Related

- data-model
- roles-and-access
