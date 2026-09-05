# Event payment options

**Who uses it:** students, parents, and anyone else who owes the team money
**Part of:** Team Portal
**Builds on:** nothing

## Why it exists

Travel fees, banquet tickets, and general donations all need to be paid
somehow, and a team collects money through more than one channel: a payment
app, a bank-to-bank transfer, and old-fashioned paper checks. Each method
needed to be shown consistently everywhere money is owed, and check payments
in particular had a real, expensive failure mode: if a family does not know
the exact legal name to write the check to, the bank will not deposit it, and
the mistake is usually discovered right before a competition when there is no
time left to fix it.

## What it does

- Wherever the portal shows an amount owed, it shows the same set of accepted
  payment methods in the same layout.
- One method is a payment app with a direct link that opens the app with the
  amount and a note already filled in.
- A second method has no such direct link (the app it uses does not support
  one), so the portal instead shows the account name to send to, with a
  copy button, and a note about what a family should type as the memo.
- A third method is a paper check. The portal states, in plain sight, the
  exact legal name the check must be written to, so a family never has to
  guess.
- Instructions for where a check should physically go (handed to a mentor, or
  mailed) are editable by an admin, so they can be updated without a code
  change.
- The same three options appear for a travel fee, a banquet ticket, and an
  open-ended donation to a mentor appreciation fund.

## How it flows

1. A student or parent sees an amount owed somewhere in the portal (a travel
   fee, a banquet charge).
2. They tap the payment-app button to pay instantly with a prefilled amount,
   or they open a details section to see the bank-transfer account and the
   check-payee name.
3. After paying by any method, they mark it as paid from their own dashboard.
4. A mentor with the right permission confirms the payment actually arrived.

## Rules and edge cases

- **The check payee name is fixed and shown exactly the same way on every
  surface that mentions checks.** A team's payment-app handle and its legal
  check-payee name are often different words, and using the wrong one is the
  exact mistake this feature exists to prevent. Nothing in the interface is
  allowed to display the payment-app name as the check payee.
- **The bank-transfer method never gets a clickable payment link,** because
  that transfer type is initiated from inside the sender's own banking app,
  not from a web link. A page that fakes a link for it just looks broken. The
  portal shows the receiving account details plus a plain instruction instead.
- **Marking something "paid" by the payer and "confirmed" by a mentor are two
  separate steps**, regardless of which of the three methods was used. This
  keeps the tracking consistent no matter how the money actually arrived.
- **The drop-off instructions for a check are admin-editable text**, not
  something hardcoded, because where a check physically goes can change
  season to season (a different mentor, a different address).
- View-as (a mentor looking at the portal as if they were a specific student,
  to help debug something) never shows the option to take a payment action:
  a mentor should never be able to accidentally trigger someone else's
  self-report button.

## What it needs to remember

The team's payment-app handle, the bank-transfer account identifier and
display name, the fixed check-payee name, and a short block of admin-editable
text describing where a check physically goes. Per payment (a fee, a ticket, a
donation): whether the payer marked it paid, and whether a mentor confirmed it,
plus who confirmed it and when.

## What the screen looks like

The same payment block appears wherever money is owed.

```
+--------------------------------------------------+
| Travel fee: $45                                   |
+--------------------------------------------------+
| [ Pay with app ]                                  |
| More ways to pay v                                 |
|   Bank transfer to: teamname   [Copy]              |
|   Memo: Travel fee - Student Name                  |
|   Check payable to: Full Legal Name                |
|   Drop off: give to a mentor at any team meeting   |
+--------------------------------------------------+
| [ I've paid ]                                      |
+--------------------------------------------------+
```

## How to check it works

- [ ] Open a travel fee, a banquet charge, and a donation prompt, and confirm
      all three show the same payment methods in the same order.
- [ ] Confirm the check-payee name shown matches the team's actual legal name,
      never the payment-app handle.
- [ ] Confirm the bank-transfer method never shows a clickable "pay now" link.
- [ ] As a mentor viewing the portal as a student (view-as), confirm no
      payment action button is available to click.
- [ ] Edit the check drop-off instructions as an admin and confirm the new
      text appears immediately on a student's payment screen.

## Related

- [events-travel-checklist.md](events-travel-checklist.md)
- [events-banquet.md](events-banquet.md)
