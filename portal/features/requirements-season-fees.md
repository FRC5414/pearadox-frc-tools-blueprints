# Season fees (a fee that is not tied to an event)

**Who uses it:** students and parents (report a payment), mentors with fee ability and admins (confirm, adjust, waive)
**Part of:** Team Portal
**Builds on:** requirements-engine.md, events-payments.md, requirements-fee-waiver-verification.md

## Why it exists

A team often charges fees that belong to no trip: a fall meal fee, a spring fee. They were tracked on a sheet, and families asked the same questions every time: how much, did you get mine, do I still owe. Making a fee an ordinary requirement means it appears wherever requirements already appear (the to-do list, home card, parent checklist, progress grids, deadline holds) without a single page re-implementing it.

## What it does

- An admin creates a requirement of the fee type with a standard amount, a deadline group, a due date and an audience (everyone, first-years or veterans). An amount can be left unset until announced.
- The fee appears on every student's to-do list and home page, and on the parent dashboard and checklist, through one shared fee block that shows the amount and the payment instructions.
- A family presses "I've submitted payment" and answers one pop-up: how did you pay (a few methods, or "I don't remember") and an optional date. The method is required, so the mentor knows where to look.
- A reported payment counts as done right away and shows an amber "reported, awaiting confirmation" state until a mentor confirms. A family can undo an unconfirmed report.
- Mentors with the fee ability open a fees page: pick a fee, see a roster with the amount editor and each student's status, and confirm, revert, mark paid or unpaid (with a method), set an adjusted amount or waive.
- A waived fee (adjusted to zero) counts as complete with nothing to pay.
- A fee with no amount known shows "amount not set", with no payment block, and the server refuses a payment report.

## How it flows

1. An admin creates the fee and its standard amount.
2. A family sees the amount and pays by the usual methods, using a standard memo line so the payer's student is identifiable.
3. The family reports payment with the method; the item turns amber and counts as done.
4. A mentor confirms it (optionally fixing the method) and it turns green. Or the mentor marks it paid directly for cash.
5. If a family needs a different amount, a mentor types an adjusted amount for that one student, or zero to waive.

## Rules and edge cases

- **The requirement resolver decides everything.** No page decides on its own whether a fee is done; this keeps the student view, the parent view and the mentor view identical.
- **A waived fee is complete with no payment record.** This deliberately differs from an event travel fee, where a zero override completes nothing. Event checklists sit outside progress totals, but a fee requirement is inside them, and a waived student must not carry an "unpaid" item into progress bars, the kiosk ring or a deadline hold.
- **A reported payment counts immediately.** A mentor's confirmation lag must not punish a family on progress bars.
- **Adjusted amounts are always typed by a mentor, never computed.**
- **A held student cannot report, but a linked parent can report for their student.** A parent names the student, validated against their links.
- **Under view-as the payment controls are hidden and the server refuses the action.**
- **Creating a fee and its standard amount is admin only;** adjusting, confirming and marking are the fee ability (or the broad verify ability). A committee member helping with money can be granted just the fee ability.
- Reads of the new data are failure tolerant, so an unmigrated deploy reads as "no fees configured" rather than taking the portal down.

## What it needs to remember

For each fee requirement: the standard amount. For each student who has an adjusted amount: the amount (zero for a waiver) and who set it. For each payment: whether the family self-reported or a mentor confirmed, the method, the date, and who verified.

## What the screen looks like

```
+------------------------------------------------------+
| Fall meal fee: $X due Sep 30                          |
| Pay by: [methods and memo line]                       |
| [ I've submitted payment ]                            |
+------------------------------------------------------+
| (pop-up) How did you pay?  (Venmo)(Zelle)(Check)      |
|          (Cash)(I don't remember)  Date: [optional]   |
|                                  [Report payment]     |
+------------------------------------------------------+
| Mentor fees page: Name | Amount | Status | Actions     |
| A. Lovelace   $X       Reported via Zelle  [Confirm]   |
| G. Hopper     $0       Waived                          |
+------------------------------------------------------+
```

## How to check it works

- [ ] Create a fee with no amount and confirm students see "amount not set" and cannot report.
- [ ] Report a payment as a family and confirm the item counts as done and shows amber until confirmed.
- [ ] Waive one student and confirm they have nothing owed on every surface.
- [ ] Negative check: a mentor without the fee or verify-everything ability cannot confirm, and a student cannot report for someone else.

## Related

- events-payments.md: the shared payment block this reuses.
- requirements-engine.md
- requirements-fee-waiver-verification.md
