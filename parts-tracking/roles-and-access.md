# Parts Tracker: roles and access

Every team member already has a role in the wider team account system
(student, mentor, admin, and so on; see `shared/accounts-and-single-sign-on.md`).
This tool layers two of its own extra roles on top: Designer and Fabricator.
It also recognizes two kinds of shared, non-personal machine identity, and
one kind of outside visitor with a link instead of an account.

## Who can do what

| Capability | Any member | Designer role | Fabricator role | Staff | Shop computer | Team computer | Guest link |
|---|---|---|---|---|---|---|---|
| View the queue, parts, dashboard | yes | yes | yes | yes | yes | yes | own requests only |
| Submit a new part | yes | yes | yes | yes | no | yes, with a required named submitter | yes, as a pending request |
| Edit or cancel a part they did not submit and are not listed on | no | yes, any part | yes, any part | yes | yes, has fabricator powers | no | no |
| Start, finish, skip, reopen a shop step | no | no | yes | yes | yes | no | no |
| Add, remove, reorder a part's routing steps | no, unless designer/submitter | yes, any part | yes, any part | yes | yes | no | no |
| Change a powder-coat color | no, unless designer/submitter | yes, any part | yes, any part | yes | yes | no | no |
| Override a part's displayed status | no | no | no | yes | no | no | no |
| Permanently delete a part | no | no | no | yes | no | no | no |
| Manage subsystems and robot-build labels | no | no | no | yes | no | no | no |
| Grant the Designer or Fabricator role | no | no | no | yes | no | no | no |
| Run the CAD drawings audit | no | no | no | yes | no | no | no |
| Start or revoke a shared-computer session | no | no | no | yes | no | no | no |
| Create a guest link, or accept or decline a guest request | no | no | no | yes | no | no | no |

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
  follows (see `shared/accounts-and-single-sign-on.md`). Staff are not
  affected by this check.

## Related

- [features/roster-and-roles.md](features/roster-and-roles.md)
- [features/shared-computer-sessions.md](features/shared-computer-sessions.md)
- [features/guest-links.md](features/guest-links.md)
- `../shared/accounts-and-single-sign-on.md`
