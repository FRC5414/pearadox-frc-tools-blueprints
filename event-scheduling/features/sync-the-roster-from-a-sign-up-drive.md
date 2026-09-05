# Sync the roster from a sign-up drive

**Who uses it:** schedule leads and mentors
**Part of:** Competition Scheduler
**Builds on:** [set-up-an-event.md](set-up-an-event.md)

## Why it exists

The team already collects "who is coming to this event, and which days" in
a separate sign-up tool. Retyping forty names by hand into the scheduler
every time is exactly the kind of busywork this tool exists to remove. This
feature connects an event's roster directly to that sign-up list, so the
people who said they are coming end up on the schedule roster automatically,
and someone who only signed up for one day of a two-day event is
automatically marked unavailable on the day they did not.

## What it does

- A lead picks one of the team's sign-up drives to attach to an event.
- Every signed-up person with a team portal account is added to the
  roster; people already on the roster are left alone rather than
  duplicated.
- Someone who signed up for only some days of a multi-day event
  automatically gets marked unavailable on the days they did not sign up
  for, labeled so it is clear that entry came from the sync rather than
  being typed by hand.
- A lead can optionally have the sync create the event's days directly from
  the drive's dates, with placeholder times to be corrected afterward in
  setup.
- Running the sync again at any point picks up new sign-ups, updates
  per-day availability for people whose days changed, and never removes
  anyone already on the roster, even if they later withdrew their sign-up;
  withdrawals are only reported for a lead to review by hand.
- Signed-up people with no team portal account are reported by name so a
  lead can add them separately as a plain roster entry.
- The event remembers which sign-up drive it is linked to, so a later sync
  is a single click instead of picking the drive again.

## How it flows

1. A lead opens an event's roster page and picks a sign-up drive from the
   team's list of them.
2. The lead chooses whether the sync should also create any event days the
   drive's dates do not already match.
3. Running the sync adds newly signed-up people, writes per-day
   unavailability for anyone who only signed up for some days, and reports
   how many were added, how many days were created, and who signed up
   without a portal account.
4. The event now remembers this drive, so the button becomes a one-click
   re-sync from then on.
5. As more people sign up (or the drive's dates change), a lead re-runs the
   sync at any time to catch up.

## Rules and edge cases

- The sync only ever adds people and availability information; it never
  removes anyone from the roster, even someone who withdrew their sign-up
  or was never counted again in a later sync. Those cases are only ever
  reported, left for a human decision.
- A person already on the roster before the first sync is left completely
  untouched by it, sign-up or not; the sync only fills gaps, it never
  overwrites hand-entered roster data.
- Every re-sync rewrites all of the sync's own per-day unavailability
  entries from scratch, so a lead who manually deletes one of those entries
  by hand should expect it to come back on the next sync; anything typed in
  by hand outside the sync is never touched.
- If the drive names a date with no matching event day and the lead did not
  choose to auto-create days, that date's sign-ups are reported as
  unmatched so the lead can add the day manually and sync again.
- The sync is meant for both small offseason events and larger in-season
  ones; for an in-season event the roster is usually chosen by a mentor
  rather than gated by who signed up, so there the sync is a convenient
  prefill rather than the only way people get added.

## What it needs to remember

For an event: which sign-up drive it is linked to, if any. The sync itself
does not keep its own separate record beyond that; everyone it adds becomes
an ordinary roster entry, and everything it writes for availability is an
ordinary availability block tagged as coming from the sync.

## What the screen looks like

```
+--------------------------------------------------+
| Import a portal sign-up drive                     |
+--------------------------------------------------+
| Drive: [ Rally 2026 sign-ups (40 signed up) v ]    |
| [x] Create event days from the drive's dates       |
+--------------------------------------------------+
| [Sync signups]                                     |
| Added 38 of 40 signed up. Created 2 day(s) with     |
| placeholder times; set real times in setup.         |
| Marked 6 day(s) unavailable from per-day signups.   |
| 2 signed up without a portal account: add by name.  |
+--------------------------------------------------+
```

## How to check it works

- [ ] Attach a sign-up drive to a brand-new event's roster and confirm every
      signed-up person with a portal account appears on the roster.
- [ ] Sync a drive where one person signed up for only one day of a two-day
      event and confirm they show as unavailable, labeled as from signups,
      on the day they did not sign up for.
- [ ] Manually remove one sync-managed unavailability entry, re-sync, and
      confirm it comes back.
- [ ] Remove someone's sign-up in the drive, re-sync, and confirm they stay
      on the roster but are reported as no longer signed up rather than
      being removed.

## Related

- [set-up-an-event.md](set-up-an-event.md)
- [enter-availability.md](enter-availability.md)
- [set-role-preferences.md](set-role-preferences.md)
