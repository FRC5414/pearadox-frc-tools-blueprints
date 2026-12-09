# Kiosk administration: events, photo review, devices

**Who uses it:** admins only
**Part of:** Team Portal
**Builds on:** a separate on-site attendance kiosk (its own tool, not covered by this file) and the team roster

## Why it exists

The on-site attendance kiosk is a touchscreen app built to keep working even
when the internet connection is flaky. A few things about it are much easier
to manage from an ordinary web page a mentor can reach from anywhere, rather
than building admin screens into the kiosk itself: deciding which special
events the kiosk should offer, reviewing a photo before a minor's face
appears on a shared screen, and turning off a specific kiosk machine. The
portal administers these three things; the on-site kiosk reads the result.

## What it does

**Special events:**
- Lets an admin create a special event (a demo, a camp day, a pipeline meeting) that becomes selectable at the kiosk
- Lets an admin choose whether time at that event should count toward a specific category of hours, or nothing at all
- Lets an admin end an event, which stops new scans, and separately preview and then send the collected time to the hours-review queue for a person to check
- Warns before making a far-future event available immediately, since anything created becomes selectable right away

**Roster photo review:**
- Lets a student upload their own photo to appear next to their name on the kiosk
- Puts every self-uploaded photo into a review queue where an admin approves or rejects it before it appears anywhere
- Lets an admin instead take someone's photo directly at a photo-taking station (a phone or tablet), which skips the review queue since an admin took it in person
- Deletes the image file for a rejected or replaced photo, while keeping a private record of who uploaded it, who reviewed it, and when

**Device management:**
- Lists every physical kiosk machine that has signed in, when it was last used, and whether it is still active
- Lets an admin revoke (turn off) a device immediately, for example if it is lost or being retired
- Getting a revoked device working again requires unlocking it again at the kiosk itself, not un-revoking it from this list

Events can also be of an overlay kind, where mentoring time is layered over normal attendance (see [staff-kiosk-mentoring-overlay.md](staff-kiosk-mentoring-overlay.md)).

## How it flows

Using a special event as the representative example:

1. An admin creates a new event: a name, a category, an hours category if any, and a single day's start and end time.
2. The event immediately becomes selectable at the physical kiosk.
3. Students scan in and out at the kiosk while it is pointed at that event.
4. The admin ends the event once it is over.
5. The admin previews exactly whose time would be sent, then separately presses "send to review," which is the only action that actually queues hours for a person to check.

## Rules and edge cases

- Ending an event never automatically credits anyone's hours. A human always has to separately choose to send the collected time to the review queue, and can preview it first.
- Once an event has any real, counted activity against it, its category and hours setting can no longer change, since changing them afterward would silently re-score people who already scanned in under the old settings. Only the exact time window it credits can still be adjusted later, for when something ran long.
- An event with genuinely nothing real recorded against it, such as a test run, can still be undone or deleted outright.
- Whether a photo actually shows the person's face clearly is judged by a human reviewer, not by any automatic check.
- An approved photo stays visible on the kiosk while a newer submission from the same person is still waiting for review, so nobody's photo disappears from the wall just because they submitted a new one.
- A person's photo is never stored at a public web address; the kiosk and the portal both only ever get a temporary, expiring link to view it.
- A device that is revoked stops working on its very next use; it does not wait for anything.
- A device that simply has not been used in a very long time is treated as expired on its own, distinct from being deliberately revoked, and there is no revoke action to press on it since there is nothing left to end.

## What it needs to remember

For each special event: its name, category, hours category, whether it is
running or over, and the time window it should credit. For each photo: who it
is of, who uploaded it, whether a student or an admin submitted it, its
current status (waiting, approved, or rejected), and, if rejected, the reason
shown back to the student. For each kiosk device: a label, when it was last
used, and whether and by whom it was turned off.

## What the screen looks like

```
+--------------------------------------------------+
| Kiosk Events                        [New event]  |
+--------------------------------------------------+
| Available at the kiosk                            |
|  Jr High Pipeline Meeting   mentoring   [End]     |
+--------------------------------------------------+
| Ended                                              |
|  Fall Demo Day   held   [Preview hours] [Send]    |
+--------------------------------------------------+

+--------------------------------------------------+
| Roster Photos to Review                            |
+--------------------------------------------------+
| [photo]  Ada Lovelace     [Approve] [Reject v]    |
+--------------------------------------------------+

+--------------------------------------------------+
| Kiosk Devices                                      |
+--------------------------------------------------+
| Front desk tablet   last used 2h ago    [Revoke]  |
| Old pit laptop        Expired                      |
+--------------------------------------------------+
```

## How to check it works

- [ ] Create a test event, have a scan happen against it, end the event, preview the hours, then send them to review and confirm they land in the hours queue.
- [ ] Upload a test photo as a student, confirm it sits in the review queue, approve it, and confirm it shows on the kiosk.
- [ ] Reject a test photo with a reason and confirm the student sees that exact reason and the image is removed.
- [ ] Revoke a device and confirm it can no longer be used at the kiosk (a revoked device should NOT still work).

## Related

- staff-admin-dashboard.md
- data-model
