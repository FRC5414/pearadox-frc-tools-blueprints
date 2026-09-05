# Staff home dashboard

**Who uses it:** mentors, admins
**Part of:** Team Portal
**Builds on:** nothing (it reads from the account and permission system, and from whichever other queues exist)

## Why it exists

Before this page existed, a mentor had to remember to separately check several
different pages to see whether anything needed their attention: new account
requests, a parent asking to be linked to their student, roster photos
waiting to be approved, hours submissions waiting for review. Nothing told a
mentor the queue was actually empty, either, so people either forgot to
check or kept re-checking pages that had nothing new. A single home page
fixes both problems: it leads with exactly what needs a human, and it says
so plainly when nothing does.

## What it does

- Shows a "Needs Your Approval" checklist at the very top of the staff home page, with one row per queue that currently has something waiting
- Each row shows how many items are waiting, so a mentor can judge the size of the work before opening it
- Clicking a row jumps straight to where the mentor can act, whether that is further down the same page or a dedicated page
- Shows one friendly all-clear message instead of a wall of queues when nothing needs attention
- Shows a short daily activity summary
- Shows a database health signal to admins (see the backups feature)
- Shows a mentor's own responses to team events or meals if they have any pending
- Gives a staff member who is also a parent a shortcut into the parent side of the portal

## How it flows

1. A mentor or admin signs in and lands on the staff home page.
2. The page checks how many items are waiting in each queue this particular staff member is allowed to act on.
3. If every queue is empty, the mentor sees one green "all caught up" message instead of a list of zeroes.
4. The mentor clicks a queue row and is taken to the right place to act on it.
5. After acting (approving, rejecting, reviewing), the count updates the next time the mentor visits the home page.

## Rules and edge cases

- A queue only shows for a staff member who actually holds the permission to act on it. A mentor without the roster permission never sees an access-request count at all, so the dashboard never becomes a list of "come ask me" items that lead nowhere for that person.
- One queue is scoped to a single person rather than to a permission: hours submissions where a student specifically named that mentor as their verifier. That queue can show a count for one mentor and nothing for another mentor with the exact same permissions.
- Counts are read fresh each time the page loads; they are not updated live. Two staff members working the same queue at the same moment might briefly see different counts until they reload.
- The empty state is a deliberate design, not an afterthought: a page full of zero-count rows invites someone to stop and study it; one clear "nothing to do" message invites them to move on with their day.
- The checklist should never grow indefinitely: a new queue is only worth adding here if it is something a mentor genuinely has to act on, not just something informational to glance at.

## What it needs to remember

Nothing of its own. It reads the current state of each underlying queue (account
access requests, parent link approvals, roster photos waiting for review, hours
submissions waiting for review, hours a specific mentor was personally asked to
verify) and a short daily activity summary. Nothing here is a separate record;
it is a live view over records that other features already keep.

## What the screen looks like

The staff home page leads with the checklist, then a short daily summary, then
whatever else applies to that particular staff member (their own event
responses, a parent shortcut if they are also a parent).

```
+--------------------------------------------------+
| Staff Home                                        |
+--------------------------------------------------+
| Needs Your Approval                               |
|  > Access requests               (3)              |
|  > Parent link requests          (1)               |
|  > Roster photos to review       (5)               |
|  > Hours to review               (12)              |
|  > Hours waiting on you           (2)              |
+--------------------------------------------------+
| Today's attendance summary        [DB: Healthy]   |
+--------------------------------------------------+
| Your event and meal responses                     |
+--------------------------------------------------+
```

When nothing is waiting, the checklist becomes a single line:

```
+--------------------------------------------------+
| Needs Your Approval                               |
|  All caught up. Nothing needs your attention.     |
+--------------------------------------------------+
```

## How to check it works

- [ ] Sign in as a mentor with at least one pending item; confirm the checklist shows the right count and clicking it opens the right place.
- [ ] Clear or approve every pending item that mentor can see; confirm the checklist switches to the all-clear message.
- [ ] Sign in as a mentor who does NOT hold the permission for a given queue; confirm that queue's row does not appear at all (a mentor should never see a work item they have no way to act on).

## Related

- staff-reports-hub.md
- staff-kiosk-admin.md
- staff-backups-recovery.md
