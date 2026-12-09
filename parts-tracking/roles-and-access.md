# Parts Tracker: roles and access

Every team member already has a role in the wider team account system
(student, mentor, admin, and so on; see `shared/accounts-and-single-sign-on.md`).
This tool layers three of its own extra roles on top: Designer, Fabricator
and Design lead.
It also recognizes two kinds of shared, non-personal machine identity, and
one kind of outside visitor with a link instead of an account.

## Who can do what

| Capability | Any member | Designer role | Fabricator role | Design lead role | Staff | Shop computer | Team computer | Guest link | Teacher |
|---|---|---|---|---|---|---|---|---|---|
| View the queue, parts, dashboard | yes | yes | yes | yes | yes | yes | yes | own requests only | yes, read only |
| Submit a new part | yes | yes | yes | yes | yes | no | yes, with a required named submitter | yes, as a pending request | no |
| Edit or cancel a part they did not submit and are not listed on | no | yes, any part | yes, any part | no | yes | yes, has fabricator powers | no | no | no |
| Start, finish, skip, reopen a shop step | no | no | yes | no | yes | yes | no | no | no |
| Add, remove, reorder a part's routing steps | no, unless designer/submitter | yes, any part | yes, any part | no | yes | yes | no | no | no |
| Change a powder-coat color | no, unless designer/submitter | yes, any part | yes, any part | no | yes | yes | no | no | no |
| Override a part's displayed status | no | no | no | no | yes | no | no | no | no |
| Permanently delete a part | no | no | no | no | yes | no | no | no | no |
| Manage subsystems and robot-build labels | no | no | no | yes | yes | no | no | no | no |
| Grant the Designer, Fabricator or Design lead role | no | no | no | no | yes | no | no | no | no |
| Run the CAD drawings audit | no | no | no | yes | yes | no | no | no | no |
| Start or revoke a shared-computer session | no | no | no | no | yes | no | no | no | no |
| Create a guest link, or accept or decline a guest request | no | no | no | no | yes | no | no | no | no |

A teacher can open the app and look at the queue, parts and dashboard, but
cannot submit a part, edit anything, or use any button that changes data,
even on a part they are somehow listed on.

A part's own submitter, and anyone specifically listed as one of its
designers, can always edit or cancel that ONE part, even without holding the
Designer role generally.

## The rules behind the table

- **Submitting stays open to everyone.** The old workflow's problem was never
  "too many requests"; it was an untrustworthy status once several people
  could move things forward inconsistently. So the low barrier to ASKING for
  a part is kept, and the two extra roles only govern who can act on
  something once it exists.
- **Designer and Fabricator are two different kinds of trust, not two
  strengths of the same one.** Designer widens who can edit or cancel any
  part (a specification-level trust). Fabricator widens who can move a
  part's shop steps forward (a status-level trust). Holding one implies
  nothing about the other, and a team building this should resist merging
  them just because they sound related.
- **Design lead is a third, separate kind of trust.** It opens only the
  subsystems page: the subsystem and robot-build lists, the links to design
  documents, and the CAD audit. It grants no power over any part, so a
  student can lead the design area without being able to alter anyone's
  parts. Like the other two roles, it is granted from the roster page.
- **Only listed kinds of account get in; anything else is refused.** The tool
  keeps an explicit list of the account types it admits (students, teachers,
  mentors, admins and committee members). Parents, and any account type the
  team invents later, are refused until someone adds that type to the list on
  purpose. Failing closed means a new kind of account never gets access by
  accident.
- **Teachers are read only everywhere.** A teacher account is admitted but
  treated as a viewer: every request that would change something is refused
  at the front door, and the individual actions also refuse a teacher, so no
  single check is the only thing standing in the way. A teacher never counts
  as staff, never holds the sub-roles, and is not offered in the pickers of
  team members (designers, submitters, and the roster).
- **A shop computer is a fabricator with no personal identity.** It can do
  everything a Fabricator-role person can do to an existing part, but it can
  never submit one, because a part's submitter is the identity that later
  editing rights key on, and a machine cannot own that.
- **A team computer is the opposite: it can only submit, and only with a
  named person attached.** It has none of the Fabricator or Designer
  powers, cannot edit anything, including the part it just submitted, and
  the name it records is an attribution, not a verified identity. See
  `features/shared-computer-sessions.md` for the reasoning.
- **A guest is not a team member at all.** A guest link never grants any
  role, is never shown any team member's name, and its requests are
  invisible to the normal queue until a staff member reviews them.
- **Membership standing gates everything for students.** A student who has
  missed a required team deadline is blocked from the whole tool
  automatically, the same rule every sibling tool in this team's toolkit
  follows (see `shared/accounts-and-single-sign-on.md`). Staff and
  teachers are not affected by this check.

## Related

- [features/roster-and-roles.md](features/roster-and-roles.md)
- [features/shared-computer-sessions.md](features/shared-computer-sessions.md)
- [features/guest-links.md](features/guest-links.md)
- `../shared/accounts-and-single-sign-on.md`
