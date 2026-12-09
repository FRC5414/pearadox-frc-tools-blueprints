# Timed runs and the run log

**Who uses it:** drivers, coaches
**Part of:** Driver Trainer
**Builds on:** [curriculum-drills.md](curriculum-drills.md)

## Why it exists

The curriculum measures transfer: does a driver get better week over week? That
needs the same run, the same length, every time, and a record a coach can keep.
Stopwatch notes on paper got lost. The trainer gives every run a fixed length
if asked, and keeps a log that can be exported to a spreadsheet.

## What it does

- A **Timed run** choice sets a fixed length (off, or from half a minute up to
  three minutes, including the length of a match's tele-operated period). The
  clock counts down and the last ten seconds turn amber.
- The run ends by itself when time is up and goes into the log with its length,
  so counts show how much the driver got done in that time.
- Start, Stop and Reset buttons, plus controller buttons and keys for each.
  Stop ends a run early and logs it; Reset throws it away.
- A **run log** under the results lists every run since the page opened:
  drill, option, time, and every metric, newest first.
- **Download CSV** saves the log as a spreadsheet file, oldest first, with one
  column per metric, so a coach can track a driver across weeks.
- Optional sound on hits, and a buzzer at the end of a timed run.

## How it flows

1. The coach chooses a drill and a timed length.
2. The driver pushes a stick (or presses Start, or the controller's menu
   button) and the clock starts.
3. At zero the run ends, the result card shows the counts, and the log gains
   a row.
4. At the end of practice the coach downloads the CSV and names the file for
   the driver.

## Rules and edge cases

- **The log lives only until the page closes.** It is on purpose: nothing about
  a person's driving is kept without them choosing to save it (see
  [saved-runs-and-score-boards.md](saved-runs-and-score-boards.md)).
- **The CSV carries no driver name.** Only the time logged, drill, option,
  length and metrics. The coach names the file.
- A run that was Stopped early is logged but is marked as not having run out,
  and is never eligible for saving.
- Metrics from different drills share one CSV; a run with no such metric just
  leaves that cell blank.
- Fields with commas or quotes are quoted correctly so a spreadsheet opens it.
- The clock comes from an injected source in the code, so tests are exact.

## What it needs to remember

Per logged run: when it happened, which drill and option, how long, whether it
ran out, and each metric label with its value.

## What the screen looks like

```
+--------------------------------+
| Timed run: [2:00]   1:12 left  |
+--------------------------------+
| Results: legs 46  walls 1 ...  |
| Goal: on pace for 51           |
+--------------------------------+
| Run log (3)    [Download CSV]  |
|  Shuttle V  2:00  46 legs ...  |
|  Circles    1:00  11 laps ...  |
+--------------------------------+
```

## How to check it works

- [ ] A 1:00 run stops itself at zero and appears in the log.
- [ ] Stopping at 0:20 logs a 20 second run.
- [ ] The CSV opens in a spreadsheet with the right columns.
- [ ] Reset removes the run being driven and adds nothing to the log.
- [ ] Closing and reopening the page empties the log.

## Related

- [ghost-and-goals.md](ghost-and-goals.md)
- [saved-runs-and-score-boards.md](saved-runs-and-score-boards.md)
