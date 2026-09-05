# Reference info and shared logins

**Who uses it:** students, mentors, admins (everyone can view the organization info;
seeing and revealing shared logins needs specific access, described below)
**Part of:** Grants Tracker
**Builds on:** nothing

## Why it exists

Every application form asks for the same handful of boilerplate facts (the
organization's legal name, tax ID, mailing address, a lead contact), and many
grant-submission websites are shared team accounts rather than personal logins.
Before this existed, one person (usually a mentor) was the sole source of both,
which meant every application stalled on a text or a phone call whenever that
person was unavailable. This page gives the whole team a shared, always-available
place for both kinds of information, without turning it into a free-for-all.

## What it does

- Shows a list of commonly needed organization facts (name, tax ID, mailing
  address, a lead contact, and similar) as label-and-value rows, each with a
  one-click copy button, visible to anyone signed in (except parents, who cannot
  use this tool at all).
- Lets people with management access add, edit, or remove these info rows.
- Shows a separate, clearly labeled section of shared logins for grant-submission
  websites: a site name, a link, a username, and a password, plus optional notes
  and an optional link to the funder it belongs to.
- Keeps that shared-logins section invisible to anyone who has not specifically
  been given the right to see it (see "Rules and edge cases").
- Stores every password encrypted, never in a way that can be read back except
  through the deliberate "Reveal" action.
- Lets people with management access grant or remove that specific reveal right
  for any individual person, one at a time, from a small access-management panel
  right on the page.
- Reveals a password only when someone with access explicitly clicks "Reveal," one
  credential at a time, and offers a copy button once revealed.

## How it flows

1. Anyone signed in (other than a parent) opens the Reference page and sees the
   organization-facts section immediately, with copy buttons on every row.
2. Someone with management access can add a new fact row, or edit or delete an
   existing one, inline.
3. If the shared-logins section has not been turned on for the whole tool yet, it
   shows a short "not set up yet" notice instead of the section.
4. Once it is turned on, anyone who has been granted reveal access also sees the
   shared-logins section: a list of sites with masked passwords.
5. Clicking "Reveal" on one login shows that password in plain text just for the
   person who clicked it, with a copy button, until they hide it again or navigate
   away.
6. Someone with management access can add a new shared login, edit an existing
   one's username, password, or notes, or grant/remove another person's reveal
   access from the same page.
7. What happens next: a revealed password is never written anywhere else in the
   tool; it exists only in that one moment for that one viewer.

## Rules and edge cases

- Management-access staff can always reveal every shared login; that comes with the
  same access level that lets them archive funders and delete applications. Anyone
  else, student or staff, needs to be added to the access list by name before they
  can see the shared-logins section at all.
- The organization-facts section and the shared-logins section have different
  visibility rules: the facts are open to any signed-in non-parent, while the
  logins are invisible by default and only open up per person.
- Passwords are stored encrypted; even the list of saved logins never includes the
  password itself in a form anyone could read without clicking "Reveal." Only the
  reveal action itself can produce the plain password, and only for someone with
  access.
- Revealing is rate limited (capped per person and overall in a short window), so
  a compromised account or a buggy integration cannot pull every password in quick
  succession.
- This is a deliberate, accepted tradeoff, not an oversight: a shared password list
  is weaker than everyone having their own personal login, but for a small team
  with a small number of shared submission-site accounts, the team chose
  convenience here on purpose. If your team's situation calls for more separation,
  give every contributor their own account with the funder directly instead of
  building this pattern.
- Changing the encryption key the tool uses to protect these passwords makes every
  password already stored unreadable; there is no built-in way to recover them
  after that, only to re-enter them by hand. Treat that key with the same care as
  any other master credential, and back it up somewhere separate from the tool
  itself before ever rotating it.
- There is currently no built-in log of who revealed which password and when; the
  access list controls who CAN reveal a login, but nothing records each individual
  reveal after the fact. A team that needs that history should add it as a small
  audit table alongside this pattern.

## What it needs to remember

For the organization facts: a short label and its value, in a chosen display order.
For each shared login: which site it is for, a link to it, a username, an
encrypted password, optional notes, and an optional link to the funder it belongs
to. Separately, the list of people (beyond management-access staff, who always
have it) currently granted the right to reveal passwords.

## What the screen looks like

Two stacked sections: an always-visible facts list, and a logins list that only
appears for people with access.

```
+--------------------------------------------------+
| Reference                                          |
+--------------------------------------------------+
| Commonly needed info                 [+ Add entry]|
| ORGANIZATION NAME   Example Robotics       [Copy]  |
| TAX ID              12-3456789             [Copy]  |
| MAILING ADDRESS     123 Example St.        [Copy]  |
+--------------------------------------------------+
| Submission site logins              [+ Add login] |
| Example Grants Portal        user: teamgrants      |
|   pass: ********      [ Reveal ]                   |
+--------------------------------------------------+
| Who can reveal passwords                           |
| [ A. Lovelace x ] [ G. Hopper x ]                  |
| [ Type a name to grant access...                 ] |
+--------------------------------------------------+
```

## How to check it works

- [ ] A plain student (not granted reveal access) can see and copy the
      organization facts, but the shared-logins section does not appear for them
      at all, not even in a locked or masked state.
- [ ] Someone freshly granted reveal access sees the shared-logins section appear
      immediately, without needing to sign out and back in.
- [ ] Clicking "Reveal" on one login shows only that login's password; every other
      login stays masked.
- [ ] Removing someone's reveal access hides the shared-logins section from them
      the next time they load the page.
- [ ] Attempting to add or reveal a shared login before the feature has been set up
      shows a plain "not configured yet" message instead of an error.

## Related

- `roles-and-access.md`: how reveal access fits alongside the tool's other
  permission levels.
- `funders-directory.md`: the optional link between a shared login and a funder.
