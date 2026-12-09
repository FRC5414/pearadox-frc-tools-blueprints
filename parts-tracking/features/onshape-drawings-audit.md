# The CAD drawings audit

**Who uses it:** design leads and staff
**Part of:** Parts Tracker
**Builds on:** [subsystems-and-robot-builds.md](subsystems-and-robot-builds.md)

## Why it exists

The drawing spot checks only run on a file that was already uploaded, so
they cannot catch the case where a custom part was designed but nobody ever
generated, or submitted, its drawing at all. This feature asks the design
software directly, one subsystem at a time, and cross-checks it against the
tracker: which custom parts have no drawing, which parts were designed but
never submitted here, which parts still carry a generic default name (a sign
nobody finished naming them), and which parts exist in the tracker but
cannot be found in the design file at all. It is a verification tool, not a
way to import or sync design data.

## What it does

- A staff member links a subsystem to its design-software document by
  pasting its web link once.
- A "Run audit" button asks the design software for that document's parts
  and drawings and builds a report.
- The report is grouped into buckets: custom parts missing a drawing, parts
  designed but never submitted here, parts still carrying a generic default
  name, parts the tracker has that the design file does not seem to have,
  parts that reference something in a different, external document, and
  parts that appear to exist twice under the same identifying name inside
  the design file (which matters, because that name is supposed to be
  unique).
- The report is cached with the exact time it ran, so staff can revisit it
  without re-running the check every time.
- If the cached report is recent, an obvious note says how old it is. Running
  again is still allowed, but a pop-up first warns that a re-run spends the
  team's limited allowance with the design service, and the person must
  confirm. It is a soft cooldown, never a block.
- Nothing here changes any part or drawing; it is read-only, informational,
  and never blocks anything.

## How it flows

1. A staff member opens the subsystems page and pastes a link to that
   subsystem's design document.
2. They press Run audit.
3. After a short wait (the check makes several requests to the outside
   design software), a report appears with its buckets and counts, plus
   when it ran.
4. Staff review the buckets and go fix whatever is missing (draw a drawing,
   submit a part, rename a default-named part) outside this feature; the
   audit does not do any of that for them.

## Rules and edge cases

- **This is advisory, exactly like the drawing spot checks: it never blocks
  anything and never turns a naming rule into a hard requirement.** A part
  with a non-conforming or default name is flagged for a human to look at,
  not rejected.
- The identifying part name is the ONLY thing that links a tracker part to a
  design-file part; two parts that happen to share an identical name in the
  design file cannot be told apart, which is itself one of the report's
  buckets, because a shared identity breaks every other feature that relies
  on that name being unique.
- The outside design service is a shared, metered connection, not a private
  one, so this feature is triggered by a button press from a design lead or staff member, never
  automatic or run on a timer, and each run's cost is capped.
- The design software's own naming convention for parts has changed over
  time (an older style with a four-digit year, a newer one with two), and
  this feature needs to tolerate both, the same as the parsing in the
  submit form.
- Cross-document references (a part that draws from a shared library
  document) are called out as their own bucket rather than being silently
  counted as "missing," since they are not actually missing, they are just
  elsewhere.
- Only subsystems that have actually been linked to a design document can be
  audited; an unlinked subsystem is simply not checked.

## What it needs to remember

For each subsystem, an optional link to its design-software document, and
the most recent audit report (its buckets of findings and their counts)
with the time it ran.

## What the screen looks like

```
+--------------------------------------------------+
| Subsystem: Intake                                  |
| Design doc: [ paste a link ]   [Run audit]         |
+--------------------------------------------------+
| Last run: Sep 3, 2026                              |
| Missing drawings (10)     Default-named (17)       |
| Never submitted (9)       Not found in CAD (1)      |
| Minted twice in CAD (1)                             |
+--------------------------------------------------+
```

## How to check it works

- [ ] Linking a document and running the audit produces a report with real
      counts, not an error, for a document that has drawings and parts.
- [ ] A custom part with no drawing appears in the missing-drawings bucket.
- [ ] A default-named part (never renamed by its designer) appears in its
      own bucket.
- [ ] A team member who is neither a design lead nor staff cannot see this
      page's Run audit control, and cannot reach it at all.
- [ ] Running the audit twice within a few minutes shows the age note and the
      confirm pop-up the second time, and confirming still runs it.
- [ ] Running the audit does not change any part, drawing, or status; only
      the cached report updates.

## Related

- [subsystems-and-robot-builds.md](subsystems-and-robot-builds.md)
- [dxf-spot-checks.md](dxf-spot-checks.md)
- [../roles-and-access.md](../roles-and-access.md)
