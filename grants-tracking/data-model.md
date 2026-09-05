# Grants Tracker: data model

Plain-language description of what this tool remembers and how the pieces relate.
No table or column names: an AI assistant rebuilding this can name things however
it likes.

## The entities

**Funder.** One organization the team has, or might have, a relationship with: a
grant program, a private foundation, a corporate sponsor, someone giving goods or
services instead of cash, an individual, or something else. Remembers its name,
what kind of organization it is, how the relationship started (a cold application,
a mentor's connection, a parent's connection, coming through a robotics-specific
program, or something else), a website, a link to where applications are
submitted, free-text notes, whether it has agreed to be named on a future public
page, and whether the team has stopped pursuing it (archived). A funder is
permanent: it exists once and is reused every season the team applies to it again.

**Application.** One funder's attempt in one specific year (a "season"). Remembers
which funder it belongs to, the season, its current stage (not open yet, open, in
progress, submitted, awarded, declined, no response, or skipped), an optional date
it opens and an optional date it is due, the amount requested and the amount
actually awarded, a link to the shared draft document, a link to the live
application, free-text notes, and who on the team is working it. A funder can have
at most one application per season.

**Question and answer.** One question asked somewhere on one application, along
with any noted length or format limit, and the answer written for it (which can be
blank until drafted). These are kept in the order they were entered. Every one of
these, across every application in every season, together makes up the searchable
answer bank: there is no separate "bank" storage, it is simply all of these at
once, indexed for text search.

**History entry.** One record of something that happened to one application:
created, its stage changed (from what, to what), submitted, awarded, or edited
(with a short description of what changed, such as which funder it moved to).
Remembers who did it and when. These accumulate forever and are never edited or
removed after the fact.

**Reference item.** One commonly needed organization fact, such as the legal name,
a tax identifier, or a mailing address: a short label and its value, kept in a
chosen display order.

**Shared login.** One shared account for a grant-submission website: which site,
a link to it, a username, an encrypted password, optional notes, and an optional
link to the funder it belongs to.

**Reveal access grant.** A record that one specific person, beyond staff with
management access (who always have it), is allowed to reveal shared login
passwords.

**Team roster entry (borrowed, not owned by this tool).** This tool does not keep
its own list of team members. It reads the team's shared roster (managed by the
team's portal system) to know who exists, their name, and whether they currently
have the one special "member" permission this tool can grant. It also reads
whether each student is currently in good standing with the team (see
`roles-and-access.md`) and, separately, a handful of anonymous demographic fields
(gender, race/ethnicity, and an economic-status indicator) used only to produce the
aggregate team demographics page.

## How they relate

```
                     +-------------------+
                     |      Funder       |
                     | (one per org,     |
                     |  permanent)       |
                     +---------+---------+
                               |
                 one funder -> many seasons
                               |
                     +---------v---------+
                     |    Application    |
                     | (one per funder   |
                     |  per season)      |
                     +----+---------+----+
                          |         |
        one application ->|         |<- one application ->
      many questions/answers      many history entries
                          |         |
             +------------v--+   +--v----------------+
             | Question/Answer|   |  History entry    |
             | (feeds the     |   |  (append-only log) |
             |  answer bank)  |   +--------------------+
             +----------------+

  Reference item                     Shared login
  (stands alone)          <---optional link---   (may name a Funder)
                                        |
                              Reveal access grant
                              (names a Team roster entry)

  Team roster entry (borrowed from the team's shared system)
    - has the "member" permission or not
    - is in good standing or not
    - carries anonymous demographic fields, read only for aggregate totals
```

## Notes on the relationships

- A **funder** exists once and outlives every season; an **application** exists
  once per funder per season and carries that year's status, dates, and money.
  This split is what makes "start next year from this year" a clone action instead
  of retyping.
- **Questions and answers** belong to exactly one application, but are searchable
  across ALL applications at once: that shared searchability, not any separate
  storage, is what the answer bank actually is.
- A **history entry** always belongs to exactly one application and is never
  attached to anything else; deleting an application removes its history with it.
- A **shared login** may optionally point at one **funder**, purely for display
  convenience (showing it on that funder's page); nothing else depends on that
  link existing.
- **Reveal access** and the tool's writing permission are two entirely separate
  grants: having one implies nothing about the other, except that management-level
  staff always have both.
- The **team roster** is the one thing this tool does not own. It is shared with
  every other tool the team uses; this tool only reads names, one permission label,
  standing, and a few anonymous demographic fields from it. See
  `how-we-built-it.md` for what that dependency means for a standalone build.
