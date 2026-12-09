# Reports hub

**Who uses it:** mentors, admins (each report is gated by its own permission label)
**Part of:** Team Portal
**Builds on:** the team roster and account permission system

## Why it exists

Before this existed, getting a contact list, a dietary list, or a demographics
breakdown meant someone hand-building a page for it, or copying data into a
separate spreadsheet by hand. Every new request meant more one-off code. The
reports hub was built around one idea: a report is a single entry in a list,
and that one entry is what decides its card on the hub page, its link in the
menu, and which permission label is required to open it. Adding a new report
should mean adding one entry, not wiring up three different places by hand.

## What it does

- Shows one hub page with a card for every report a team can run
- Only shows a card for a report the signed-in staff member's permission labels actually allow; admins see every card
- Applies the same shared "who counts" filters across every report scoped to team members (for example: everyone, only people who registered, only people who applied, only people accepted), so a count of "62 active members" means the same 62 people in every report that shows it
- Lets a report be exported to a spreadsheet file with one click
- Includes team chat reports: who has not answered a message poll, and an upload-based report of which students open the chat at all (see [staff-slack-roster-tools.md](staff-slack-roster-tools.md))
- Lets some reports copy a list of email addresses straight to the clipboard, ready to paste into an email program
- Groups household-scoped reports (financial notes, volunteers, employers) by family rather than by student, so both guardians of a family show up, not just one
- Keeps the hub's menu links and its cards generated from the same underlying list, so they can never drift out of sync with each other

## How it flows

1. A staff member opens the reports hub.
2. Only the cards their account is permitted to see appear.
3. They open a report. It defaults to active team members, with filter tabs for registration, application, or acceptance status where that distinction makes sense for that report.
4. They search or filter within the report as needed.
5. They export the current view to a spreadsheet file, or copy a list of emails to the clipboard.
6. There is no separate "run the report" step; the numbers are always current because the report reads live from the roster and its related records.

## Rules and edge cases

- Every report scoped to team members uses the exact same shared filter logic rather than each report writing its own version of "who counts." This is the single biggest anti-drift decision in the whole hub: five reports independently deciding who is "active" is how five different numbers for the same thing happen.
- A person who has missed a required deadline is hidden from every report by default, with a toggle to show them anyway. The idea is that a mentor working from a report should not be reaching out to someone who is about to be marked inactive.
- Adding a report is meant to be adding ONE entry to a shared list: that one entry is what decides the hub card, the menu link, and the gating permission, so it is not possible to add a visible report card with no permission behind it.
- A report reachable at all still needs the underlying permission actively granted to that specific account; an admin role is the one exception that bypasses every individual permission.
- Household-scoped reports intentionally do not use the person-level filter tabs (registration / application / accepted), because a household is not a single person's status; they instead scope to every guardian linked to an active team member.

## What it needs to remember

The hub itself stores nothing new. For each report it reads whatever the
underlying feature already keeps: roster and registration details, application
answers, hours records, or messaging-app join status. The one thing that IS
specific to the hub is the catalog itself: for each report, its name, which
permission gates it, and which shared filters apply to it.

## What the screen looks like

```
+--------------------------------------------------+
| Reports                                           |
+--------------------------------------------------+
| [Demographics] [Contacts] [Allergies]  [Alumni]  |
| [Volunteers]   [Employers][Free-text]  [Slack]    |
+--------------------------------------------------+
```

A single report page:

```
+--------------------------------------------------+
| Contacts Report                    [Export file] |
+--------------------------------------------------+
| All | Registered | Applied | Accepted             |
+--------------------------------------------------+
| Name              Email          Phone   Grade    |
| Ada Lovelace       ada@...       555-...  10th     |
| Grace Hopper       grace@...     555-...  11th     |
+--------------------------------------------------+
```

## How to check it works

- [ ] Sign in with a permission that unlocks one report but not another; confirm only the permitted card shows.
- [ ] Open a report, switch its filter tab, and confirm both the on-screen count and the exported file reflect the new filter.
- [ ] Export a report and confirm the file opens correctly in a spreadsheet program with the columns you saw on screen.
- [ ] Sign in with an account that has no report permissions at all; confirm the hub shows zero report cards (it should not fall back to showing everything).

## Related

- staff-admin-dashboard.md
- staff-alumni.md
- staff-roster-import.md
- data-model
