# Roles and access

Six roles decide which side of the portal a person sees at all: student,
parent, teacher, mentor, admin, and committee member. The teacher role is not
a staff role. Within the staff roles
(mentor, committee member, admin), individual abilities are granted person
by person on top of the role, so two mentors can have genuinely different
access. The table below picks representative capabilities across the whole
portal; each area's own feature files go into more detail for that area.

## Role by capability

| Capability | Student | Parent | Teacher | Mentor (default) | Mentor (with permission) | Admin | Committee member |
|---|---|---|---|---|---|---|---|
| Register for their own account | Yes | Yes, after their student exists | No, invited by an admin | No, admin-approved | No, admin-approved | No, admin-approved | No, admin-approved |
| See own dashboard and checklist | Yes | Yes, for a linked student only | Own teacher home | n/a | n/a | n/a | n/a |
| Hold individually granted extra abilities | No | No | No | A small default bundle | Yes, as granted | Bypasses all checks | Yes, as granted (none by default) |
| Grant staff abilities to other staff | No | No | No | No | No | Yes | No |
| Grant a tool-specific student sub-role | No | No | No | If the matching management ability | If the matching management ability | Yes | If the matching management ability |
| Approve pending parent links or access requests | No | No | No | No | No | Yes | No |
| See every student's requirement progress | No | No | No | No | Yes, with a training ability | Yes | Yes, with a training ability |
| Verify a fee or waiver item | No | No | No | Yes, broad verification is a default | Yes, narrowly, with a matching ability | Yes | Yes, with a matching ability |
| Place or clear a deadline-miss hold | No | No | No | No | No | Yes | No |
| Review submitted applications | No | No | No | No | Yes, with a review ability | Yes | Yes, with a review ability |
| See demographic or financial reports | No | No | No | No | Yes, with the matching ability | Yes | Yes, with the matching ability |
| Manage a travel event's roster and rooms | No | No | No | Read some fields | Yes, with a travel ability | Yes | Yes, with a travel ability |
| Review outreach or mentoring hours | No | No | No | No | Yes, with an hours ability | Yes | Yes, with an hours ability |
| View own attendance and hours | Yes | Yes, for a linked student | n/a | n/a | n/a | n/a | n/a |
| See the staff home page and its approval queues | No | No | No | Yes | Yes | Yes | Yes |
| Open a given report on the reports hub | No | No | No | Only with that report's ability | Only with that report's ability | Yes, every report | Only with that report's ability |
| Manage kiosk devices or review roster photos | No | No | No | No | No, role-gated not ability-gated | Yes | No |
| Turn a login off, or start a "view as" preview | No | No | No | No | No | Yes | No |
| Continue a "view as" preview an admin started | No | No | No | Yes | Yes | Yes | Yes |
| Look up any student's basics, guardians, and allergies (read only) | No | No | Yes (narrower fields) | Yes, by default | Yes | Yes | Only with the roster ability |
| Sign up for meetings and competition days as a supervising teacher | No | No | Yes, if on the season's teacher list | No | No | Admin may assign | No |
| See every teacher's support totals | No | No | Yes | No | No | Yes | No |
| Download the school room-request spreadsheet | No | No | No | No | Only with the facilities ability | Yes | Only with the facilities ability |
| Play the team vocabulary game | Yes | No | No | Yes | Yes | Yes | Yes |
| Submit outreach or mentoring hours | Yes | No | No | No | No | No | No |
| Manage the shared event registry | No | No | No | No | Yes, with an hours ability | Yes | Yes, with an hours ability |
| Delete an event registry entry | No | No | No | No | No | Yes | No |
| Download a full report including guardian contact details | No | No | No | No | No | Yes | No |
| See the database backup health signal | No | No | No | No | No, role-gated not ability-gated | Yes | No |

## The rules behind it

- **The teacher role is fenced, not audited.** A teacher session may open only
  an explicit short list of pages and data calls; everything else redirects or
  refuses before it runs. This is safer than reviewing every "any signed-in
  person" page by hand, because a page added next year is refused by default.
  A teacher has no extra abilities and never impersonates anyone; only an admin
  may preview a teacher's screen, read only.
- **Every sibling tool admits an explicit list of roles.** A teacher is read
  only there, and a role invented later is refused until each tool opts it in.

- **Permissions are labels attached to one account, not a second tier of
  roles.** Granting one mentor a travel-management label doesn't change
  what any other mentor can do, and the same mentor can hold several labels
  or none beyond their defaults.
- **Admins bypass every individual check.** There is no way to configure an
  admin account down to less access than any other admin, and nothing needs
  to be granted to one.
- **Mentors start with a small, sensible default bundle** (seeing the
  roster, handling routine verification); committee members start with
  nothing, so every ability they hold was a deliberate individual choice.
- **Every gated report or view ties to exactly one named ability**, listed
  in a single catalog. A staff member without that ability simply doesn't
  see the report's card, rather than seeing it and hitting an error when
  they open it.
- **Reading and writing are sometimes gated separately, on purpose.** A
  handful of views (a shared sign-up sheet, poll results) are open to any
  staff member so they can help out day to day, while creating, editing, or
  exporting the same data needs a specific ability. This is a deliberate
  pattern, not an oversight, and it's worth copying rather than treating as
  a gap.
- **A named, one-off exception exists outside the ability system.** A form
  can name one specific staff member as its reviewer for a single item (for
  example, who a student names to vouch for their mentoring hours), and
  that person can act on just that one item with no standing ability
  needed. This is meant for one-off assignments, not as a substitute for a
  real ability grant.
- **Sibling tools grant their own narrow student abilities from their own
  roster pages, using the same account and the same underlying label
  system.** A student can hold a sub-role in one sibling tool (for example,
  a design or fabrication role in a parts-tracking tool) without that
  ability ever showing up in the main staff-permission screen, since it
  belongs to that tool, not to the portal's own staff features.
- **A student's standing narrows their access automatically, independent of
  role or permission.** Missing a participation deadline puts a student on
  hold; this isn't a role or a permission switch, it's a separate status
  checked live at the moment of an action. A held student keeps everything
  that helps them catch up (their own checklist, submitting forms or hours,
  taking a self-assessment) but loses actions that use up a limited shared
  resource, like a training seat, an event sign-up slot, or a meal-count
  response.
- **A parent's access always follows one approved link to one specific
  student.** It is read-only and never becomes a roster-wide view; a parent
  never sees another family's information, a review queue, or a
  staff-facing report.
- **Some especially sensitive admin actions are gated by role, not by a
  grantable ability, on purpose.** Turning a login off, starting a "view
  as" preview of someone else, and administering the on-site kiosk (a wall
  of minors' photos, a device's on/off switch) are treated as more
  sensitive than an ordinary reporting ability, so they sit outside the
  granular grant system entirely. Only a mentor already inside a preview an
  admin started can continue it; a mentor can never start their own.
- **One person, one role per account.** Someone who is both a parent and a
  staff member holds two separate accounts with two different sign-in
  identifiers, not one account wearing two hats.
- **A few actions are treated as too sensitive to hand out with a simple
  ability grant at all.** Permanently deleting a shared registry entry, and
  downloading a report that includes guardian contact details rather than
  just viewing it on screen, are both admin-only with no grantable ability
  in between, even though a related, softer action (renaming or merging an
  entry, viewing the same report on screen) is available to a mentor with
  the matching ability.
- **A staff member who is also a parent still holds two separate accounts**
  (one per role, as above), but their staff home page offers a convenience
  link straight into their own separate parent account's view, so they
  don't have to sign out and back in just to check on their own student.

- **Pods.** Students act on their own picks only. A pod's own mentor, admins,
  and holders of the pods ability give out the lead and double-duty jobs.
  Committee members and parents see no pods, even with the ability. A pod's
  student lead records as-built dates for their own pod only and loses that
  right with the lead job.
- **Travel selection** needs the travel management ability; students and
  parents never see picks or core marks.
- **Volunteer lists** have a per-list coordinator that is data, not a
  permission (any parent account can coordinate one list), plus an overall
  coordinator ability. One central function decides every volunteer action.
- **Mentor-only reads** (the first pass on applications and mini projects) are
  tied to the review ability. The decision letters page is admin only because
  it emails families.
- **Fee adjustments** need the fee ability or the broad verify ability;
  creating a fee is admin only.
- **Roster groups and driving score boards** use the roster ability; a student
  sees only their own runs.
