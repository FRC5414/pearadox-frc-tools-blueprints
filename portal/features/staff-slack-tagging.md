# Tag in Slack: chasing the right people in a thread

**Who uses it:** mentors and coordinators on the screens that carry the button
**Part of:** Team Portal
**Builds on:** staff-slack-sync-digest.md

## Why it exists

Reminders land best where students already are. A mentor would write a message in the team chat, then hand-type every name that still owed a form, a poll answer or a training. Names were wrong, order was random, and nobody noticed when the list was stale. This feature lets a mentor post their own message in Slack, paste its link into the portal, and have the portal reply under it with exactly the right people tagged.

## What it does

- One shared "Tag in Slack" control appears on every screen where someone is chasing people: an event's travel form and food poll reminders, a standalone food poll, a training day, each deadline group on the training progress grid, each sign-up drive (who is signed up and who is interested for a session), a volunteer list's week, and the poll responses report.
- The mentor's own words stay theirs. The portal only posts the reply with the names.
- A reply can carry several lists at once, each under a bold heading, so chasing two things at an event is one post. On the training progress grid there is one list per requirement still open ("still need to pass this assessment", "still need to reach the target hours"), including a "not enough hours scheduled" list.
- On a sign-up drive with the "helpers do not use a spot" rule on, the signed-up list splits into students who still need hours and helpers who have met them.
- A preview shows the lists and counts before anything posts. Each list has a checkbox with a count, nothing is ticked on a sign-up drive when it opens, and a warning appears if none of the people are in Slack yet.
- People are listed in the order Slack will display their names, not the portal's order, so the list reads alphabetically to the reader.

## How it flows

1. The mentor posts a message in the team channel.
2. On the portal screen, they paste the message link and choose which lists to include.
3. The portal checks the link first, so a wrong link fails before anything lands in a channel.
4. It posts one reply in that thread and reports how many people were tagged.

## Rules and edge cases

- **No request ever carries a list of people.** Each request names a key (a poll, an event, a requirement) and the server recomputes who is on it. A tampered request cannot choose who the team's Slack app mentions, and someone who finished while the page sat open drops off instead of being chased.
- **An empty list is dropped.** A task everyone finished leaves no bare heading; a reply where every list is empty is refused and nothing is posted.
- **A person on two lists counts once** in the confirmation, which reports people, not lines.
- **A reply too long to read in full is refused, not clipped,** because a nudge folded behind "see more" defeats its purpose.
- **Some lists are deliberately never offered.** The travel fee is not a list: tagging names into a channel the whole team reads would publish who has not paid, which is different from who has not filled in a form.
- **Held and inactive students are left out** and counted, so the post does not chase someone whose account is paused.
- **People who are not in Slack** are named in plain text where they would have been tagged, so nobody silently drops off.
- **Parents and staff** can be tagged too, through their own Slack ids that the membership sync fills.
- **Plain failures:** the app not being in the channel is turned into one sentence naming the fix.
- Posting is rate limited per person and gated by the ability for that screen (training management, travel management, food polls, sign-ups, or the list's coordinator).

## What it needs to remember

Each person's Slack account id (kept in step by the membership sync). Nothing about a post is stored beyond Slack's own thread.

## What the screen looks like

```
+------------------------------------------------------------+
| Tag in Slack                                                |
| Slack message link: [paste link here]                           |
| [x] Travel form (7)    [x] Food poll (4)    [ ] ...          |
| Preview: "These students still need to complete the form..." |
| Not in Slack yet: 2 (named as text)                          |
|                                          [Post reply]        |
+------------------------------------------------------------+
```

## How to check it works

- [ ] Paste a link to a real message and confirm one reply appears under it with the right people tagged.
- [ ] Finish one list's task for everyone, post again, and confirm no heading for it appears.
- [ ] Paste a bad link and confirm nothing posts.
- [ ] Negative check: confirm a held student is not tagged and that a fee list is never offered.

## Related

- staff-slack-sync-digest.md: where Slack ids come from.
- staff-slack-roster-tools.md: the poll responses report and other Slack tools.
- events-food-polls.md, events-sign-ups.md, training-required-for-spring.md
