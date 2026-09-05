# Database backups and recovery

**Who uses it:** admins (see the health signal); nobody triggers it directly
**Part of:** Team Portal
**Builds on:** nothing

## Why it exists

All of the team's shared data lives in one database. If it were ever lost or
badly corrupted with no backup, there would be nothing to restore. Because
nobody has a reason to check a backup process unless disaster strikes, the
backup needed to actively speak up when it stops working, rather than
silently going stale for months with nobody noticing.

## What it does

- Makes an automatic, encrypted copy of the database's data on a recurring schedule, stored somewhere separate from the live system
- Checks how fresh the newest backup copy is, on its own recurring schedule, and treats "too old," "never configured," and "the check itself could not run" as separate warning states, none of them shown as healthy
- Shows a quick health signal on the staff home page for admins
- Forces the weekly team-inbox summary email to go out specifically because a backup problem needs attention, even in a week where nothing else in that email would have been worth sending
- Is paired with a written recovery runbook: the steps someone actually follows to restore from a backup if that day ever comes

## How it flows

1. On a recurring schedule, a backup job makes an encrypted copy of the database.
2. On a separate recurring schedule, a freshness check looks at when the newest backup copy was made.
3. If the newest copy is recent enough, the staff home page shows a healthy signal.
4. If it is too old, was never configured, or the check itself could not run, the signal turns to a warning, and that same warning forces its way into that week's summary email so a person actually sees it.
5. If disaster ever strikes, an admin follows the written recovery steps to restore from the newest good copy.

## Rules and edge cases

- An unverifiable backup (the freshness check itself failing to run) is treated exactly as seriously as a genuinely stale one. "We could not tell" is never shown as healthy.
- The home page signal and the weekly email use two different thresholds on purpose: the home page is the quick daily glance with a tighter threshold, and the email is the "you definitely missed this" alarm with a looser one, so a truly broken backup is caught quickly without the weekly email crying wolf over an ordinary short delay.
- Nobody watches the backup's storage location day to day, which is exactly why this feature exists instead of trusting that a backup job will silently keep succeeding forever.
- The database's own records are backed up on a schedule today; files stored separately from the database (uploaded documents, photos) are not yet covered by this same automatic backup, only the database rows that describe them are.

## What it needs to remember

Nothing new inside the main database. It reads the backup storage location's
own history to determine freshness, and keeps a short record of the last time
each scheduled check ran and what it found.

## What the screen looks like

```
+--------------------------------------------------+
| Staff Home                                         |
+--------------------------------------------------+
| [Database backups: Healthy]                        |
+--------------------------------------------------+
```

A stale or unverifiable backup instead shows a warning color with a short
explanation of which of the three problem states applies.

## How to check it works

- [ ] Confirm the home page signal reads healthy shortly after a normal backup run.
- [ ] Temporarily break the freshness check's own access to the backup location and confirm the signal turns to a warning rather than silently disappearing.
- [ ] Confirm a week where the signal shows a warning still results in a summary email even if every other section of that email would have been empty.
- [ ] Confirm the signal does NOT read healthy when the freshness check itself cannot run (a failed check should never be read as "no news is good news").

## Related

- staff-slack-sync-digest.md
- staff-database-keepalive.md
