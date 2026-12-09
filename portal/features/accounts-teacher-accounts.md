# Teacher accounts

**Who uses it:** teachers (the supervising adults from the schools the team draws from), admins (who invite them)
**Part of:** Portal
**Builds on:** [accounts-sign-in.md](accounts-sign-in.md), [accounts-roles-and-permissions.md](accounts-roles-and-permissions.md)

## Why it exists

Meetings and competitions need a school-employed adult in the room, and the
team asks those teachers to cover a fair share of the season. The schedule
used to live in a spreadsheet that an admin filled in by hand after a round of
texts. Teachers are not students, parents, or mentors: they should look up any
student's basics, sign themselves up for meetings, and see their own totals,
and nothing else. Another kind of account, built small on purpose, does that.

## What it does

- Adds a **teacher** role that is NOT one of the staff roles. Every existing
  "any staff member" check keeps refusing it, so no old screen opens to a
  teacher by accident.
- An admin invites teachers by typing rows of name, email, and school (up to
  twenty at a time). Each invited person gets an email with a link to set a
  password.
- After setting a password, the teacher signs in with email and password, or
  with the Google button if that address is a Google account.
- Each teacher belongs to one of the schools, which drives the "my school"
  view of the roster.
- A teacher lands on their own home page, with their totals, their next few
  sign-ups, how many upcoming meetings still need a teacher, and links to the
  sign-up page, the team calendar, and the code of conduct.
- An admin can turn a **parent account into a teacher account** in place, for
  a parent whose students graduated and who now supervises.
- Every other tool that uses the team sign-in lets a teacher in read only.

## How it flows

1. An admin opens the Teachers tab of the season calendar admin and types the
   invite rows. Each row is handled on its own: a typo in one never undoes
   another, and the result lists what happened per row.
2. If the email already belongs to any account, that row is reported as
   "already has an account" and skipped. The existing account is never
   touched.
3. Otherwise the portal creates the account, links it to this season's teacher
   list (claiming a same-named unlinked entry if there is one), and emails the
   welcome link.
4. The teacher follows the link, sets a password, and from then on can sign in.
5. To convert a parent, the admin picks the parent on the Parents page,
   chooses Teacher and a school, and confirms. Nothing is emailed; the person
   signs in as before, after signing out and back in once.

## Rules and edge cases

- **A fence, not an audit.** The portal has dozens of pages that accept "any
  signed-in person". Rather than decide each one and trust it to stay
  decided, the front gate lets a teacher reach only an explicit short list of
  pages and data endpoints (their own section, the team calendar, the code of
  conduct, the tools list, and saving the light or dark choice). Everything
  else redirects (pages) or refuses (data calls). A new teacher feature adds
  its own path to that list and its own guarded route; it never widens a shared
  one.
- **Teachers never act as someone else.** Only an admin can preview what a
  teacher sees, and that preview is read only.
- **A teacher has no extra abilities**, never appears in the screen where
  mentors are granted abilities, and is on no staff mailing list.
- **A teacher's login is their email address.** Never show it as a label; use
  the display name. Converted parents keep their old login name, which may not
  be an email at all.
- **Invite emails are account mail, not campaign mail.** The rule that the
  portal never sends reminders to students or parents does not apply here.
- **Conversion changes the role, nothing else.** The parent's links to
  students stay on file as history but grant nothing, because the fence keeps
  them away from every parent page. It also clears any "verify your email" or
  "change your password" flags, since the fence would trap a teacher on those
  pages. The conversion confirm adds a soft warning if the parent is still
  linked to an active student.
- **An open session keeps its old role** until the person signs out, so tell a
  converted parent to sign out and back in.
- **New roles fail closed in sibling tools.** Each tool admits an explicit
  list of roles (see below); the next role you invent is refused everywhere
  until you decide, tool by tool, what it gets.

## Sibling tools

A teacher sees every sibling tool the way a plain student would, with no
sub-roles and no ability to change anything. Each tool applies the same four
rules: an explicit list of admitted roles; every non-read request from a
teacher answered with a short "view only" refusal (signing out excepted); the
standing check passes a teacher without looking for a student record; and
rosters, pickers, and directories list students and staff only, so teachers
never show up as members.

## What it needs to remember

A teacher account remembers its school. Each season has a **teacher list**:
plain names, each optionally linked to a teacher account (a teacher may never
have a login, and an admin can still schedule them). Sign-ups hang off that
list, not off the account, so history survives a teacher being re-invited.

## What the screen looks like

```
+--------------------------------------------------+
| Invite teachers                                   |
| Name            Email              School    [x]  |
| Ada Lovelace    ada@example.org    School A       |
| [ + Add row ]                      [ Send invites ]|
+--------------------------------------------------+
| Row 1: invited.  Row 2: already has an account.   |
+--------------------------------------------------+
```

## How to check it works

- [ ] Invite a made-up teacher, follow the emailed link, set a password, and
      confirm you land on the teacher home page.
- [ ] Invite an email that already has an account: it is skipped and the
      account is unchanged.
- [ ] Convert a test parent to a teacher and confirm the parent pages are gone.
- [ ] **Should NOT work:** signed in as a teacher, open an admin page, a parent
      page, or the student dashboard. Each should send you back to the teacher
      home.
- [ ] **Should NOT work:** a teacher attempting a write in a sibling tool.

## Related

- [accounts-teacher-roster-view.md](accounts-teacher-roster-view.md)
- [season-teacher-meeting-signups.md](season-teacher-meeting-signups.md)
- [accounts-view-as.md](accounts-view-as.md)
- [../../shared/accounts-and-single-sign-on.md](../../shared/accounts-and-single-sign-on.md)
