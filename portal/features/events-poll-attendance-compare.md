# Compare food poll answers to who actually showed up

**Who uses it:** mentors with permission to manage food polls
**Part of:** Team Portal
**Builds on:** [events-food-polls.md](events-food-polls.md),
[attendance-records-and-views.md](attendance-records-and-views.md)

## Why it exists

A food poll answer only predicts who will show up; it does not guarantee it.
Ordering food for a regular meeting works better when a mentor can quickly see
who answered the poll but did not actually check in that day (so their portion
can be skipped or given away), and who checked in but never answered (so they
can be asked what they want next time). This feature lines up a standalone
poll's answers against the same day's building check-in records automatically.

## What it does

- A mentor picks one standalone food poll from a dropdown.
- The page sorts everyone into groups: answered and showed up, answered but
  did not show up, showed up but never answered, and guest answers (which
  cannot be checked against attendance at all).
- Someone who answered with an "I don't need a meal" choice and then did not
  show up is pulled out of the "answered but did not show up" group into its
  own small note, since that is expected behavior, not something to chase.
- Each matched person's check-in and check-out time shows alongside their poll
  answer.
- This tool only works for standalone polls tied to a regular meeting day; a
  poll tied to a travel event is out of scope, since attendance is not tracked
  that way at an away competition.

## How it flows

1. A mentor with the right permission opens the comparison page.
2. They choose a recent standalone poll from the list.
3. The page fetches that poll's answers and that day's check-in records, and
   sorts everyone into the four groups automatically.
4. The mentor uses the "showed up but never answered" list to follow up with
   people directly, and uses the "answered but did not show up" list (minus
   the no-meal responders) to figure out where extra food can be redirected.

## Rules and edge cases

- **Someone who said they did not need a meal, and then did not show up, is
  never counted the same as someone who silently ignored the poll.** Chasing
  the first group wastes everyone's time; chasing the second group is the
  point of the feature.
- **A very brief check-in still counts as "showed up."** There is no minimum
  time requirement in this version.
- **This only works for a poll tied to a calendar date, never a poll tied to
  a travel event**, since building check-in records do not exist for an
  away competition.
- Access to this comparison is limited to mentors with the same permission
  that manages food polls, since it exposes attendance patterns alongside meal
  answers, not just who wants what to eat.

## What it needs to remember

Nothing new: it reads the food poll's existing answers (see
[events-food-polls.md](events-food-polls.md)) and the day's existing check-in
records (see [attendance-records-and-views.md](attendance-records-and-views.md))
and combines them for display only. Nothing about the comparison itself is
stored.

## What the screen looks like

```
+--------------------------------------------------+
| Poll Compare        Poll: [Pizza Night, Sat v]     |
+--------------------------------------------------+
| Answered & showed up (18)                          |
| Answered, not at check-in (2)                      |
|   (1 said "no meal needed" and is not listed here) |
| Showed up, no answer (3)                           |
| Guest answers (1, unmatched)                        |
+--------------------------------------------------+
```

## How to check it works

- [ ] Pick a recent standalone poll and confirm everyone who answered and
      checked in shows in the matched group with their check-in time.
- [ ] Confirm someone who answered "I don't need a meal" and never checked in
      is excluded from the "did not show up" list.
- [ ] Confirm a poll tied to a travel event is not available in the picker, or
      shows a clear message that it is out of scope.
- [ ] As a staff member without the food-poll management permission, confirm
      the comparison page is not reachable.

## Related

- [events-food-polls.md](events-food-polls.md)
- [attendance-records-and-views.md](attendance-records-and-views.md)
