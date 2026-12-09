# Slack membership sync and weekly digest

**Who uses it:** mentors and admins (with the Slack permission) work the roster; every team member with a linked account is a subject of it; the team's shared inbox receives the weekly summary
**Part of:** Team Portal
**Builds on:** the team roster and each family's messaging-app preference

## Why it exists

Slack does not offer a way to email-invite an entire group at once on the plan
most teams are on: someone still has to send every invite by hand from
inside Slack's own screen. What this feature replaces is not the invite
itself, but all the bookkeeping around it: who should be invited, who
actually joined, who needs a nudge, and remembering to check at all.

## What it does

- Builds a list of exactly who should be invited: active, fully registered students whose family agreed to it, grouped by school and grade so the right group channels can be attached
- Reads Slack's own member list and marks each person joined or not yet joined, without ever sending an invite itself
- Flags anyone invited a while ago who still has not joined, so they can be nudged
- Lets a mentor mark someone invited with one click, and click-to-copy the exact channel names to paste into Slack's invite screen
- Automatically emails a short weekly summary to the team's shared inbox: newly eligible people to invite, and people invited a while back who still have not joined
- Groups a family's guardians by graduation year with an expiration date for unused invites, since permission to join is a family decision
- Lets a student or a parent raise their hand with one click if they never received an invite, landing in a small queue for a mentor to work
- Skips the weekly email entirely when there is truly nothing to report, unless something unrelated needs attention that week (see the backups feature)

## How it flows

1. On a recurring schedule, the system checks Slack's member list against the roster automatically, with no person involved.
2. It marks students and parents as joined or not joined based on matching email addresses.
3. It composes a short digest: newly eligible people to invite, and people invited a while ago who still have not joined.
4. It emails that digest to the team's shared inbox.
5. A mentor can also press "sync now" any time, and browse a report page to mark invites sent and copy addresses or channel names.
6. The mentor sends the actual invite from inside Slack itself; this feature never sends one.

## Rules and edge cases

- Only students whose registration is complete, and whose family agreed to Slack, ever appear as invite-eligible; a family can opt out entirely.
- A person counts as "joined" purely by matching their email address against Slack's member list. Someone who joins under a different email shows as not joined until that is fixed by hand.
- A person who has missed a required deadline drops out of the invite list automatically, since the team should not be actively growing that person's group access right before their account is deactivated.
- If the digest would be completely empty that week, no email goes out, unless something else genuinely needs a human's attention, in which case an email still goes out for that reason alone.
- The weekly timing is approximate on a free hosting plan's scheduled jobs: it fires sometime within the scheduled hour rather than to the minute, which is fine for a once-a-week nudge.
- Which channels belong to which school or grade lives in a small piece of configuration a developer edits directly. A school with no matching entry shows a warning rather than being silently skipped.
- A person can be deactivated on Slack's side rather than simply never having joined. This shows as its own distinct status, since the fix there is reactivating their existing account, not sending them a brand-new invite.
- A scheduled job like this one has no person logged in to prove who it is, so it needs its own way to identify itself to the system, separate from a normal staff sign-in.
- Because a serverless host does not keep its own logs around for long, the job also keeps a short history of its own runs (did it actually fire last week, and what happened), so a missing scheduled email is diagnosable instead of a mystery.

## What it needs to remember

For every student and parent: whether they have been invited, roughly when,
and whether the last sync found them as an actual Slack member. A timestamp of
the last successful sync. A short history of the weekly job's own runs, so
someone can tell whether last week's scheduled email actually fired.

## What the screen looks like

```
+--------------------------------------------------+
| Slack Roster                          [Sync now] |
+--------------------------------------------------+
| Invite requests waiting                    (2)   |
+--------------------------------------------------+
| Example High, Class of 2029                        |
|  Channels to attach: [general] [2029] [example-hs]|
|  Ada Lovelace          Joined                      |
|  Grace Hopper          Invited 12d ago  [Resend?]  |
+--------------------------------------------------+
| Parents by class year, invites expire June 30      |
+--------------------------------------------------+
```

## How to check it works

- [ ] Press "sync now" and confirm at least one known member's status updates to Joined.
- [ ] Preview the weekly digest without sending it, and confirm the right people appear in each section.
- [ ] Confirm a family that opted out of Slack never appears anywhere on the invite list.
- [ ] Confirm that after multiple consecutive weeks with nothing to report, no digest email is sent (it should NOT arrive when there is nothing to say and nothing else needs attention).

## Related

- staff-roster-import.md
- staff-slack-tagging.md: tagging people in a thread
- staff-slack-roster-tools.md: names, groups, poll responses and activity
- staff-email-layer.md
- staff-team-chat-invite-card.md
