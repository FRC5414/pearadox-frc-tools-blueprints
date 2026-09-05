# Set role preferences

**Who uses it:** schedule leads and mentors (entering); students answer a
portal poll that can feed this automatically
**Part of:** Competition Scheduler
**Builds on:** [set-up-an-event.md](set-up-an-event.md)

## Why it exists

The old spreadsheets had a side sheet of "primary and secondary skills" that
nobody kept current and the schedule itself never read. This tool makes role
preference the actual input the schedule generator fills seats from: who
wants which job, in what order, and roughly what share of that job's shifts
they should end up with. Typing that list by hand for forty people is slow,
so a lead can instead import it straight from an interest poll the team
already runs in its portal.

## What it does

- For each person on the roster, a lead picks which jobs they are willing to
  work, marks each as a first choice or a backup choice, and can set a rough
  target share of that job's shifts (three pit bosses splitting a job evenly,
  or 40/40/20 when one of them is newer).
- A job's list of members is also the pool the generator draws from first:
  jobs that need general coverage (most scouting seats) also pull in anyone
  else on the roster once the dedicated members run out.
- A lead can instead import preferences from a team interest poll run in the
  portal: pick the poll, and the tool shows every poll answer option lined
  up against this event's jobs, matching by name.
- The import is a preview first, nothing written until the lead confirms:
  unmatched answer options are shown with a dropdown to point them at the
  right job, or to skip that option entirely.
- On import, a person's first-choice answer becomes their first-choice job
  here; second and third choices both become backup choices.
- The import never overwrites a person who already has a hand-entered role
  list, unless the lead explicitly ticks a box to replace it.
- People who answered the poll but are not yet on this event's roster are
  listed by name so the lead can add them first and import again.

## How it flows

1. A lead opens a person's role list from the roster page and ticks the
   jobs that person is willing to work, marking first choice versus backup
   and, optionally, a target share.
2. For a whole roster at once, a lead instead opens the poll import, picks a
   poll, and reviews the preview: which answer options matched a job
   automatically, which need a manual pick, and how many people will be
   affected.
3. The lead resolves every unmatched option (pick a job or skip it) and
   decides whether to overwrite people who already have a role list.
4. Confirming writes the role lists in one step and reports how many people
   were seeded, how many were left alone, and how many answered but are not
   on the roster yet.
5. From here the schedule generator uses these lists (see the next feature)
   to decide who fills which seat.

## Rules and edge cases

- Matching poll answers to jobs is exact after trimming spaces and ignoring
  capitalization, never a fuzzy guess: a mismatch is shown to a human to fix
  rather than silently pointed at the closest-sounding job.
- A target share left blank is not the same as zero: people with no target
  split whatever share is left over evenly among themselves, and shares that
  do not add up to a full share for a job are stretched to fit.
- The import only ever runs against a draft event; seeding preferences under
  a schedule that is already published would leave the version students see
  out of date until it were republished anyway.
- Running the import again is allowed and is how a late poll answer gets
  in; a person already seeded is skipped unless the lead ticks the overwrite
  box, which clears any pairing choice (see pit scouting pairs) on their
  existing rows.
- One poll answer can currently point at only one job. An event that
  duplicates a job for two robots (two pit crews, two drive teams) needs a
  lead to hand-add the second job's members after importing a generic
  answer like "Pit Crew".
- Mentors, parents, and other adults are not asked by the poll; their role
  lists are always entered by hand.
- Someone who answered the poll without ever signing in to the portal has
  no way to be matched to a roster person, since matching relies on the
  poll knowing who answered.

## What it needs to remember

For each person and job pairing: whether it is a first choice or a backup
choice, and an optional target share of that job's shifts for that person.
Nothing about poll answers themselves is kept once imported; only the
resulting choice-and-share rows remain.

## What the screen looks like

```
+--------------------------------------------------+
| Roles for Ada Lovelace                    [Save]  |
+--------------------------------------------------+
| [x] Pit Boss      primary   share: 40             |
| [x] Pit Crew      backup    share:                |
| [ ] Scout                                          |
| [ ] Media                                          |
+--------------------------------------------------+
| Part-time hours per day (blank = full time): ___   |
+--------------------------------------------------+
```

```
+--------------------------------------------------+
| Seed roles from a portal poll                     |
+--------------------------------------------------+
| Poll: [ Rally role interest (answered 22) v ]      |
+--------------------------------------------------+
| Drive Team (5414)   -> [ Pick a job...      v ]   |
| Pit Crew            -> Pit Crew (matched)          |
| Scout               -> Scout (matched)             |
+--------------------------------------------------+
| 20 of 22 responders match roster people   [Seed 20]|
+--------------------------------------------------+
```

## How to check it works

- [ ] Give one person a first-choice and a backup job by hand and confirm
      both show up in the generator's candidate list for those jobs.
- [ ] Run the poll import against a poll with at least one answer that does
      not match any job name, and confirm the confirm button stays disabled
      until that option is mapped or skipped.
- [ ] Confirm the import, then run it again without ticking overwrite, and
      confirm the people it already seeded are left untouched.

## Related

- [set-up-an-event.md](set-up-an-event.md)
- [generate-a-schedule.md](generate-a-schedule.md)
- [pit-scouting-pairs.md](pit-scouting-pairs.md)
