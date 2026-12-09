# Grants Tracker: roles and access

## Who can do what

| Capability | Parent | Student (view only) | Student (member) or any staff | Staff (management access) |
|---|---|---|---|---|
| Sign in to the tool at all | No | Yes (teachers too, read only) | Yes | Yes |
| View funders, applications, the answer bank, the dashboard | - | Yes | Yes | Yes |
| View organization reference facts | - | Yes | Yes | Yes |
| View anonymized team demographics | - | Yes | Yes | Yes |
| Create a new funder | - | No | Yes | Yes |
| Edit, archive, or delete a funder | - | No | No | Yes |
| Create a new application | - | No | Yes | Yes |
| Edit an application (stage, dates, amounts, funder, season) | - | No | Yes | Yes |
| Delete an application | - | No | No | Yes |
| Add, edit, or remove a question and answer | - | No | Yes | Yes |
| Use the AI-assisted paste-and-extract dialog | - | No | Yes | Yes |
| Use the historical backfill import loop | - | No | Yes | Yes |
| Run a season rollover | - | No | No | Yes |
| Add, edit, or remove a reference fact | - | No | No | Yes |
| See the shared-logins section on the Reference page | - | Only if individually granted | Only if individually granted | Yes, always |
| Reveal a shared login's password | - | Only if individually granted | Only if individually granted | Yes, always |
| Grant/revoke reveal access for a specific person | - | No | No | Yes |
| Set a funder's "may be named publicly" flag | - | No | No | Yes |
| Grant or remove the "member" writing permission (the roster page) | - | No | No | Yes |

"Student (view only)" and "any staff" are separated in the table only because a
plain student cannot write while every staff account can by default; the row for
write actions is otherwise identical for a student who has been individually
granted the member permission and for any staff account.

## The rules behind the table

- **Parents are blocked from this entire tool**, not just from certain pages. This
  tool is for people doing the team's fundraising and grant-writing work, and
  parent accounts on the team's shared sign-in system are never part of that work
  here.
- **Only listed kinds of account get in; anything else is refused.** The tool
  keeps an explicit list of the account types it admits (students, teachers,
  and staff). Parents, and any account type the team creates later, are
  refused until someone adds that type on purpose. Failing closed means a new
  kind of account never gets in by accident.
- **Teachers are read only.** A teacher account is admitted and can view
  everything a plain student can view, but every request that would change
  something is refused at the front door, and each write action and permission
  check refuses a teacher again on its own, so a stray grant cannot give one
  write power or reveal access to shared logins. A teacher is never counted as
  staff, is never offered in the people pickers or the roster, and is not
  subject to the student standing check, since they are not students.
- **Any signed-in student, teacher, mentor, or admin can view everything by default.**
  There is no "staff only" wall around ordinary reading in this tool: amounts,
  drafts, and every answer in the bank are visible to the whole team, on the theory
  that grant writing benefits from everyone being able to see what has worked
  before.
- **Writing splits into two tiers, not three.** The first tier ("member") covers
  every everyday action: creating funders and applications, editing them, and
  writing questions and answers. Every staff account has this automatically; a
  student needs to be granted it individually (`roster-and-permissions.md`). The
  second tier ("management") covers everything destructive or organization-wide:
  deleting anything, editing or archiving an existing funder, running a season
  rollover, changing reference facts, deciding who may reveal shared logins, and
  deciding which funders may be named publicly. Management access is never given
  to a student; it is a staff-only additional permission, granted by an admin.
- **Reveal access for shared logins is its own separate list**, independent of the
  writing tiers above. A student with full member write access still cannot see
  shared login passwords unless someone with management access adds them to that
  specific list by name. Management-access staff always have reveal access
  automatically.
- **Team membership standing gates the whole tool for students, automatically.**
  If a student's team membership falls out of good standing (for example, they
  have missed a deadline required elsewhere in the team's systems), their access
  here is suspended entirely, for both reading and writing, until that is
  resolved. This check happens on every page load and is not specific to grants:
  it is the same standing rule every one of the team's tools uses, so a change made
  in one place (a mentor clearing a hold, for instance) restores access here
  automatically with no separate step. If the standing check itself cannot be
  completed due to a temporary problem, it lets the person in rather than locking
  out the whole team over a glitch.
- **Staff roles are not all identical.** A plain staff account (without the
  management permission) can do everything a member-permission student can do, but
  nothing more; only staff SPECIFICALLY granted management access can delete
  things, edit or archive funders, run a rollover, or reveal shared logins by
  default. An admin-equivalent account bypasses every permission check
  automatically.
