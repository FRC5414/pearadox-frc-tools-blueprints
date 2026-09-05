# Database keepalive

**Who uses it:** nobody directly; it is an invisible background job admins rely on
**Part of:** Team Portal
**Builds on:** nothing

## Why it exists

The shared database runs on a free hosting tier that automatically pauses a
project after a period with no activity, to save the host money on idle
projects. Because several of the team's tools all share this one database, a
pause takes every one of them down at once until someone notices and manually
restarts the project. During the season, normal daily traffic keeps this from
happening by accident. A quiet stretch, like early summer or a holiday break,
is exactly when it would.

## What it does

- Runs once a day on its own schedule, whether or not anyone used any connected tool that day
- Does the smallest possible thing that counts as activity to the hosting platform: one harmless database read
- Identifies itself with its own credential, separate from a normal staff sign-in, since a scheduled job has no person logged in to prove who it is
- Records that it ran, and whether it succeeded, so someone checking later can confirm it is alive rather than just hoping

## How it flows

1. Once a day, the hosting platform triggers this job automatically, with no person involved.
2. The job proves it is allowed to run using its own credential.
3. It performs one trivial database read.
4. It records that the run happened and whether it succeeded.

## Rules and edge cases

- This job exists purely to generate harmless activity; it does not check or fix anything else about the system.
- A free hosting plan typically allows only a small, fixed number of scheduled jobs per project, and each one fires only approximately on time, sometime within the scheduled hour rather than to the exact minute. That is fine for something that only needs to happen once a day.
- If the team ever upgrades off the free database tier, this job becomes unnecessary, though harmless to leave running. Removing it would free up one of the small number of scheduled-job slots for something else.
- A separate daily backup job (see the backups feature) also happens to generate database activity every day, which incidentally helps too, but it can fail silently on its own, so it is not relied on as the actual keepalive.

## What it needs to remember

The outcome of its own last run, so its health can be checked later.

## What the screen looks like

There is no page for this feature; it has no visible interface. Conceptually,
its only trace is a line in a short run history:

```
+--------------------------------------------------+
| Scheduled job: daily database keepalive           |
|  Last run: today, ok                               |
+--------------------------------------------------+
```

## How to check it works

- [ ] Confirm a run record exists dated within the last day.
- [ ] Try triggering the job's own address without its credential and confirm it is refused (it should NOT run for a caller that does not present it).
- [ ] After a stretch of genuinely nobody using any connected tool, confirm the shared database is still reachable rather than showing as paused.

## Related

- staff-backups-recovery.md
