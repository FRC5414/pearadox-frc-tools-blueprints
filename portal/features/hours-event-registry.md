# The shared event registry

**Who uses it:** mentors and admins (maintain it); every tool in the team's
software collection reads from it
**Part of:** Team Portal
**Builds on:** [hours-tigers-and-mentoring.md](hours-tigers-and-mentoring.md)

## Why it exists

Students type the name of the event they helped at freely on their hours
forms, which means the same real event ends up spelled dozens of different
ways over the years ("xmas parade," "Christmas Parade," "christmas parade
setup"). Answering "how many total hours has the team logged at the Christmas
Parade, across every year" is impossible without first grouping those
spellings together. Beyond hours, other tools this team uses (an outreach
history site, a media library, a competition scheduler) all need to refer to
the same list of recurring events too. This feature is that one shared list:
built once, in one place, and read by everything else.

## What it does

- Keeps a single list of the team's recurring events (a specific parade, a
  camp the team runs, a competition), each with a category label like
  outreach, camp, competition, or internal team business.
- Every event category carries a simple yes-or-no flag for whether hours
  logged there are eligible to count toward the outreach-hours tracking
  feature. Outreach events and camps are eligible; competitions and internal
  team events are not.
- A mentor reviews the messy list of free-text event names students have
  typed on their hours submissions, and the tool suggests groups of names that
  are probably the same real event (folding in obvious spelling variants and
  common abbreviations).
- A mentor confirms or adjusts each suggested grouping, either creating a new
  entry in the shared list or attaching the group to an existing one. Nothing
  is grouped automatically without a person confirming it.
- Renaming or deleting an entry in the registry is possible; deleting one
  never deletes the underlying hours records, it only ungroups them so they
  can be regrouped later.

## How it flows

1. Students submit hours with whatever event name they typed (see
   [hours-tigers-and-mentoring.md](hours-tigers-and-mentoring.md)).
2. A mentor opens the registry screen and sees the list of not-yet-grouped
   spellings, along with suggested groupings.
3. The mentor confirms a group, either creating a brand-new registry entry or
   folding it into an existing one.
4. From then on, every hours record in that group is linked to the same
   registry entry, so a report can total hours across every year and every
   spelling at once.
5. Other tools that need to refer to "the same events" (an outreach archive,
   a media library, a scheduler) read this same list rather than keeping
   their own copy.

## Rules and edge cases

- **A category is just a label; behavior is decided by a separate flag, not
  the label's name.** This matters because a team will eventually want to add
  a new category, or merge two categories into one, and neither of those
  should require touching every tool that reads this list. Adding a category
  is one addition to the list of allowed labels; merging two categories is one
  update to the affected rows.
- **No other tool that reads this list is allowed to check what a category's
  label actually says.** Every reader keys its behavior off the eligibility
  flag (or, for a tool whose entire purpose is about one specific category, it
  may look for that category by name, since that is genuinely part of its
  job). This indirection is what keeps adding or renaming a category cheap.
- **An entry whose category has since been retired from the allowed list
  still works exactly as before**, using whatever flag value it was last
  given. The registry screen marks it as needing a fresh category chosen, but
  nothing breaks in the meantime.
- **Grouping never changes whether an hours submission counts toward
  anything.** It only links a record to a shared name; the counting rules in
  [hours-tigers-and-mentoring.md](hours-tigers-and-mentoring.md) are
  completely unaffected by whether a record has been grouped yet.
- **Deleting a registry entry is limited to the most trusted admin role**,
  because other tools may already be displaying that entry's name; the
  underlying hours records survive the deletion and simply return to the
  ungrouped list.
- **Renaming an entry can orphan anything elsewhere that stored the old name
  as plain text** (a media library's photo tags, for example) rather than a
  reference to this list; the edit screen warns about this when a name
  changes.
- **The original, exact spelling a student typed is always kept**, even after
  it is grouped, so regrouping later is always possible and nothing a student
  wrote is ever lost.

## What it needs to remember

For each registry entry: its name, its category label, whether it is eligible
for outreach-hours counting (derived from the category, not set directly), and
any notes. For each hours submission: the exact free-text event name the
student typed, kept forever, plus an optional link to one registry entry.

## What the screen looks like

```
+--------------------------------------------------+
| Event Registry                                    |
+--------------------------------------------------+
| Ungrouped labels                                   |
|  [x] xmas parade         [x] christmas parade set  |
|  [x] Christmas Parade                              |
|  Suggested group: "Christmas Parade" (3 spellings) |
|            [ Group into: Christmas Parade v ] [Go] |
+--------------------------------------------------+
| Registry                                           |
|  Christmas Parade    outreach     42 hours linked  |
|  Regional Comp       competition  0 hours linked   |
+--------------------------------------------------+
```

## How to check it works

- [ ] Confirm a suggested grouping is never applied automatically; a mentor
      must confirm it before any labels are linked.
- [ ] Group a set of spellings into a new registry entry and confirm total
      hours reported for that entry now include all of them.
- [ ] Delete a registry entry and confirm its linked hours submissions remain
      intact, showing back up as ungrouped rather than being deleted.
- [ ] Confirm changing an entry's category updates whether it is eligible for
      outreach-hours counting, without anyone having to set that separately.

## Related

- [hours-tigers-and-mentoring.md](hours-tigers-and-mentoring.md)
- [../data-model.md](../data-model.md)
