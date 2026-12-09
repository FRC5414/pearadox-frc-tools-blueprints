# Roles and access

## Role by capability

| Role | Public gallery | Browse internal library | Upload | Review, publish, manage vocabulary and upload links | Manage roster grants and tagging rules |
|---|---|---|---|---|---|
| Visitor, no account | Yes | No | No | No | No |
| Parent | Yes | No, always the public gallery only | No | No | No |
| Student, no grants yet | Yes | No, sees an "access pending" message | No | No | No |
| Student, library-access grant | Yes | Yes | No | No | No |
| Student, upload grant | Yes | Yes | Yes | No | No |
| Student, review grant (student leader) | Yes | Yes | Only if separately granted | Yes | No |
| Staff (mentor or other adult/senior leader) | Yes | Yes | Yes | Yes | Only with the extra management grant |
| Administrator | Yes | Yes | Yes | Yes | Yes |
| Teacher (supervising adult) | Yes | Only with a library grant, like a student; view only | No | No | No |
| Guest with a secret upload address | Yes | No | Only through that address, always waiting for review | No | No |

## The rules behind it

- **Every stronger library-related role includes browsing.** Holding upload
  access, review access, or the management grant all automatically include
  the ability to browse the internal library; a person only needs the
  weakest "library access" grant on its own if browsing is all they should
  do.
- **Upload and review are separate grants, not a ladder.** A student leader
  granted the review role does not automatically get upload access, and the
  other way around. Both can be granted to the same person, but neither
  implies the other.
- **Parents are a special case.** A parent can sign in, but always lands on
  the public gallery only. There is no grant that opens the internal library
  to a parent account, because the internal library holds unpublished
  material, including photos of minors, that only team members review.
- **A new self-created account starts with nothing.** Anyone can create a
  basic team account, so a fresh account alone must never be enough to open
  the internal library. A student's account has to be explicitly granted
  library access by staff before they see anything beyond the public
  gallery. Until then, they see a short "ask a mentor to enable this"
  message rather than a dead end.
- **Two tiers of staff.** Everyday staff (mentors and other adult or senior
  leaders) already have full browsing, uploading, and reviewing rights with
  no extra setup. Managing OTHER people's access, and editing the automatic
  tagging rules that apply library-wide, needs one further management grant,
  so an ordinary staff account cannot accidentally rewrite tagging rules for
  the whole archive.
- **Access follows team standing automatically.** A student who falls out of
  good standing with the team (for example, by missing a membership
  deadline tracked elsewhere in the team's systems) loses internal library
  access immediately, with no separate step needed here, and gets it back
  automatically the moment their standing is restored. This check runs on
  every visit to the internal library; if it cannot be checked for some
  technical reason, access is allowed rather than the whole library locking
  out everyone by accident. The public gallery never runs this check, since
  it needs no account at all.
- **Teachers can look, never change.** Only an explicit list of roles is
  admitted at all (students, teachers, staff), so a role added to the shared
  account system later is refused until someone adds it on purpose. Every
  teacher request that would change something is refused at the front door,
  and the upload, review, and manage checks answer no for a teacher whatever
  grants the account holds. Teachers never appear in the roster, the upload
  station picker, or the Drive access group.
- **Removing is a reviewer action; purging is staff only.** Reviewers can
  send items to the trash and restore them. Only staff can purge. Everything
  about a guest address is the manager's to switch on and extend, while any
  reviewer can switch it off.
- **A guest is not a member.** A person on a guest address is never given a
  signed-in identity, so none of the member checks can be fooled by one.
- **A shared upload station is not an account.** A shared, walk-up computer
  set up for uploading (see `features/upload-station.md`) can only add
  pending uploads; it never counts as a signed-in member and can never
  browse, tag, review, or publish anything.
- **Viewing full-size media inside the internal library is a separate
  question from all of the above.** Whether the actual storage provider lets
  a signed-in member view full-size images and play video (as opposed to the
  small preview shown in the browsing grid) can depend on a setting on the
  storage side, not on anything this tool's own access grants control. See
  `limitations-and-backlog.md`.
