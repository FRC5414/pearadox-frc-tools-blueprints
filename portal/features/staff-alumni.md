# Alumni tracking (phase one)

**Who uses it:** mentors and admins with the contacts permission (viewing the report); graduated team members (a read-only landing page)
**Part of:** Team Portal
**Builds on:** staff-reports-hub.md, the team roster's membership status

## Why it exists

When a season ended, a graduated student's account used to funnel them right
back into next season's re-registration flow, which made no sense for someone
who was not coming back. Phase one stops that, and gives mentors a single
place to stay in touch with graduates and their families.

## What it does

- Marks a graduated team member's account with a distinct status so it stops being treated as an active or returning member
- Shows a graduated member who logs in a simple landing page explaining their account still works, that more alumni features are planned, and how to reach a mentor about their record
- Lists every graduate across every past season in one report, collapsed to a single row per person even when they have several past-season records
- Lets that report be filtered by graduating class
- Lets a mentor copy graduate emails, family emails, or both, and export the whole list to a spreadsheet
- Reuses the team's existing contact-list permission rather than adding a new one, since this is fundamentally a contact list

## How it flows

1. A mentor marks a student's status as graduated at the end of their final season.
2. If that person logs in afterward, they land on the simple graduate page instead of being pushed into re-registration.
3. A mentor viewing the alumni report sees every graduate, one row each, with their most recent known contact details.
4. The mentor filters by class year, picks an email scope (graduate, family, or both), and copies the list or exports it to a spreadsheet.

## Rules and edge cases

- A person's most recent season record wins for their name and current contact details, but family email addresses are gathered from every past season's record, since a guardian link might only exist on an older season's record.
- A graduate is matched across seasons by their account first, then by their student number, so the same person never shows up as two separate rows just because they have several season records.
- The graduate landing page is read-only in phase one. There is nowhere yet for a graduate to update their own information themselves.
- A handful of family accounts from students who left without a formal graduation are not yet connected to any student record, so they do not appear in this report yet; that is a known gap, not a deliberate exclusion.
- Graduates are excluded from every other report, from attendance, and from training progress, since none of that applies to someone no longer on the team.

## What it needs to remember

For each graduate: which seasons they were on the team, their most recent
contact details, and every guardian's contact details gathered across the
seasons they have a record for.

## What the screen looks like

```
+--------------------------------------------------+
| Alumni Report                       [Export file]|
+--------------------------------------------------+
| Class: [2026] [2027] [2028] [All]                 |
| Email scope: (o) Alumni  ( ) Family  ( ) Both     |
+--------------------------------------------------+
| Name              Class    Email        Family     |
| Ada Lovelace       2026    ada@...      parent@... |
| Grace Hopper       2027    grace@...    parent@... |
+--------------------------------------------------+
| [Copy emails]                                       |
+--------------------------------------------------+
```

The graduate's own landing page:

```
+--------------------------------------------------+
| Your account is still here                        |
+--------------------------------------------------+
| Congratulations on graduating. Alumni features are|
| still being built. If anything on your record     |
| needs fixing, contact a mentor.                    |
+--------------------------------------------------+
```

## How to check it works

- [ ] Mark a test account's status as graduated, then sign in as that account and confirm the graduate landing page shows instead of re-registration.
- [ ] Open the alumni report and confirm that person appears exactly once, with the correct class year.
- [ ] Filter the report by a class year and confirm only that class appears.
- [ ] Confirm a graduated member does NOT show up in the regular active-roster reports or the attendance summary.

## Related

- staff-reports-hub.md
- data-model
