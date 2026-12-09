# Naming people on screen

**Who uses it:** every role
**Part of:** Portal
**Builds on:** [accounts-registration.md](accounts-registration.md), [accounts-parent-accounts.md](accounts-parent-accounts.md)

## Why it exists

A student's login name is their school ID number, and a parent's can be an
email address. Early screens printed whatever the account stored, so the top
bar showed a child's ID number next to the theme toggle. Separately, a student
has a legal first name and a preferred one, and different documents need
different ones: a parent skimming a checklist wants the name they call their
child, while a form a principal signs must match the school's records.

## What it does

- Every label for a person comes from one helper that knows the rules. A
  student is shown by their profile name; anyone else by display name.
- A name that cannot be found shows nothing, or a neutral "(no name on file)"
  where text is required. An ID number or an email address is never the
  fallback.
- Staff accounts with no display name may be shown by their login, but never a
  login that holds an ID number or an address.
- Parent pages (the dashboard, the checklist, and the travel form) name a
  student by **legal first name**, falling back to preferred only if no legal
  name is on file. Staff and student screens keep the preferred name.
- The district travel form and its admin overview, export, and printable packet
  use the **legal** first name, and they read the current legal name when they
  render, so a corrected name reaches the next download with no cleanup.
- The "viewing as" banner and the top bar use the same helper.

## Rules and edge cases

- **The signed-in token carries no name** (its shape is shared with every other
  tool and is a contract), so the name is looked up on the server. One lookup
  serves both the page layout and the page.
- **Lookups fail soft.** A failed read logs the account id only and shows no
  name; it never breaks a layout.
- **A username with five or more digits in a row is never shown**, which also
  hides the older guardian login forms built from a student number.
- **Different documents, different names, on purpose.** Do not unify them. A
  rule that applies to one document (the travel form) is its own helper, not a
  site-wide switch.

## What it needs to remember

A student's legal first name, preferred first name, and last name on each
season's record. Accounts remember a display name when they have one.

## What the screen looks like

A small label in the top bar and the "viewing as" banner, and student names
inside parent pages.

```
+--------------------------------------------------+
| Team Portal                  Grace H.   [moon]    |
+--------------------------------------------------+
| Parent view: Grace's checklist (legal first name)  |
+--------------------------------------------------+
```

## How to check it works

- [ ] Sign in as a student: the top bar shows a name, never an ID number.
- [ ] Sign in as a parent of a student with a preferred name: the dashboard
      shows the legal first name.
- [ ] Correct a legal name and download the travel packet again: the new name
      appears.
- [ ] **Should NOT work:** any screen printing a student ID or an email address
      as a person's label.

## Related

- [accounts-view-as.md](accounts-view-as.md)
- [events-travel-checklist.md](events-travel-checklist.md)
