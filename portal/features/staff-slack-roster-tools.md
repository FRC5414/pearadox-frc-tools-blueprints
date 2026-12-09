# Slack roster tools: names, groups, strays, poll responses, activity

**Who uses it:** mentors and admins with the Slack ability
**Part of:** Team Portal
**Builds on:** staff-slack-sync-digest.md, staff-slack-tagging.md

## Why it exists

Once the roster knew who was in the team's chat, more questions followed. Who has not answered the emoji poll? Who never opens Slack at all? Who is in the workspace but is nobody the team knows? And could the chat name and group everyone consistently without a mentor doing it by hand? These tools answer them from the roster, keeping the rule that the portal is careful about writing to Slack.

## What it does

- **Poll responses report.** Paste the link to a message the team polled with emoji. The report names active students who have not reacted, in four separate buckets: responded (a reaction or a thread reply), still missing, not in that channel (the poll never reached them), and no Slack account (they need an invite). A button tags the still-missing list in the poll's own thread.
- **Activity report.** An admin uploads the member analytics file that Slack's admin pages export. The page shows which active students opened Slack in the range: not active, active, not in the file, no Slack account, with days active, messages and last active, sortable, with a button to copy emails.
- **Display names.** One panel names each Slack account once, from the roster, in a standard form so new people are recognizable: students show a name and school and graduation year, parents show their name and their student, mentors show a first name and a role tag, alumni show a name and year.
- **User groups.** A panel keeps team-wide groups in step with the roster (all active students, one per school, one per graduating class), so a group ping reaches whoever is active now.
- **Accounts without a match.** One click checks every Slack account against the roster and splits what is left into nobody known and only matched to people who have since left, with per-row notes (keep, an alumnus, a parent who is now a mentor) so the list stays actionable.

## How it flows

1. Staff open the Slack roster page; the panels sit under the invite list.
2. For polls: paste a link, read the four buckets, tag the missing.
3. For activity: export from Slack's admin pages, upload the file, read the buckets.
4. For names and groups: preview the plan, then press one confirmed push. After one person has pushed by hand, the weekly job keeps it going.

## Rules and edge cases

- **Four buckets, never one.** "Did not answer" and "was never asked" need different fixes, and merging them sends a mentor chasing the wrong people.
- **The poll report reads reactions only.** Votes in a poll app are invisible to it, and the page says so. Reaction lists are read in full so the report cannot invent names, and a failure to read channel members degrades to "unknown", never to a wrong answer.
- **A link to a reply is safe:** only replies in the polled message's own thread count.
- **The activity report is an upload, not live data,** because the vendor's analytics API is closed to this kind of workspace. Only the latest upload is kept, and only Slack account ids and numbers are stored, never names or emails. Rows match by account id first, then email, then a unique name, and never guess between two people with one name.
- **Group membership is replaced, never merged,** so hand-added people disappear. Hand-managed groups must use other names.
- **Guard rails on groups:** an empty target list is never written (so a new season with no roster yet empties nothing), a very large removal needs a person to confirm, old graduated classes are never touched, and channels are only added. The weekly run starts only after a human pushed once.
- **Names are set once.** After an account is named it is never changed again, so a student who changes their name mid-season keeps it. Held students are named too; inactive ones are skipped.
- **One account fitting several roles** takes the first that applies: student, then parent, then mentor, then alumnus.
- **Missed-deadline students are hidden by default** on the reports, with a toggle.
- Notes on strays are written as one list in a single save so two quick clicks cannot lose one.

## What it needs to remember

Each person's Slack account id, the set of accounts already named, the group switches and last-push time, the latest activity upload (ids and numbers only), and per-account notes on strays.

## What the screen looks like

```
+------------------------------------------------------------+
| Poll responses   Link: [............]  [Read poll]           |
| Responded 71 | Still missing 12 [Tag them] | Not in channel 4 | No account 9 |
+------------------------------------------------------------+
| Activity (upload)  Range: 30 days  [Upload file]            |
| Not active (14)  Active (80)  Not in file (3)  No account (9)|
+------------------------------------------------------------+
```

## How to check it works

- [ ] Run the poll report on a message you know a few people reacted to and confirm they land under responded.
- [ ] Upload an export and confirm a student with zero days appears under not active.
- [ ] Preview the group plan before pushing, and confirm held students are out of the target list.
- [ ] Negative check: confirm a mentor or parent in the export is never listed in the student activity buckets.

## Related

- staff-slack-sync-digest.md, staff-slack-tagging.md, staff-reports-hub.md
