# Roles and access

## Who can do what

| Capability | Plain member | Pearadoc editor (student) | Staff |
|---|---|---|---|
| Browse and search everything except VIP contacts | Yes | Yes | Yes |
| View VIP contacts | No | Yes | Yes |
| Add and edit documents, events, teams, assists, robots | No | Yes | Yes |
| Use the batch assist logger | No | Yes | Yes |
| View the TIGER events list, expand its rows | Yes | Yes | Yes |
| Fix or merge TIGER event rows (flagged until approved) | No | Yes | Yes |
| Approve a fix, or undo an approved one | No | No | Yes |
| Add and edit VIP contacts | No | No | Yes |
| Delete any record outright | No | No | Yes |
| Attach an event to a series | No | Yes | Yes |
| Grant or remove the editor role (roster page) | No | No | Yes |

"Staff" means a mentor, an admin, or another recognized team-leadership
role, granted team-wide rather than per app. "Pearadoc editor" is a role
granted specifically for this app, one student at a time, from its own
roster page.

## The rules behind it

- **Anyone signed in to the team's shared account system can browse.**
  There is no separate account for this app; it recognizes the same
  sign-in used across every team tool.
- **Only listed kinds of account get in; anything else is refused.** The app
  keeps an explicit list of the account types it admits (students, teachers,
  mentors, admins and committee members). Parents, and any account type the
  team creates later, are refused until someone adds that type on purpose.
  Failing closed means a new kind of account never gets in by accident.
- **Teachers are read only.** A teacher account can browse and search like a
  plain member, but every request that would change anything is refused, a
  teacher never counts as staff or an editor, and teachers do not appear in
  member directories. The standing rule does not apply to them since they are
  not students.
- **A parent account cannot open this app at all.** It is built for team
  members and staff, not families, and a parent is redirected elsewhere on
  sign-in.
- **A student stops appearing here automatically if they fall out of good
  standing with the team** (for example, missing a required team
  commitment), the same rule the team's other internal tools use. Nothing
  about this app has to be told separately; it checks the same shared
  standing record every time.
- **The editor role is a deliberate, one-at-a-time grant**, never automatic
  just for being a student. Staff always have full editing rights with no
  separate grant needed.
- **Fixes are trusted in two steps.** An editor's fix shows at once so the
  list stays useful, but it is flagged until a mentor approves it, and only
  approval changes the central hour entries. Editors can undo their team's
  unchecked fixes; only staff can undo an approved one.
- **Viewing VIP contacts is broader than editing them.** Both editors and
  staff can look; only staff can add, change, or remove a contact. This is
  the one place viewing and editing do not line up the same way as
  everywhere else in the app.
- **Every one of these checks happens on the server**, not just by hiding a
  button, so guessing a page's address does not get around any of them.

## Related

- `features/editor-roster.md`
- `features/vip-contacts.md`
- `features/tiger-events.md`
- `features/editing-and-maintenance.md`
