# Team chat app join card

**Who uses it:** students and parents
**Part of:** Team Portal
**Builds on:** nothing

## Why it exists

Many teams also run a separate mobile group-messaging app for day-to-day team
communication (distinct from whichever tool handles the more heavily tracked
invite-and-membership flow, if the team has one of those too). New students
and their families were not reliably finding their way to it, so a
lightweight, dismissible prompt was added right on the dashboards they
already visit.

## What it does

- Shows a card on the student dashboard and the parent dashboard inviting them to join the team's group-chat app
- Includes a join button, a copyable invite code, and a scannable QR code, so it works whether someone has the app already or a completely separate device
- Can be dismissed by the viewer, and stays dismissed on that same device and browser
- Uses the same shared dismiss-button style as similar prompts elsewhere on the dashboard, so a card is recognizable as safe to close

## How it flows

1. A student or parent visits their dashboard and sees the join card, unless they have dismissed it before.
2. They tap the join button, scan the QR code with a phone camera, or copy the invite code to paste into the chat app themselves.
3. They join the group-chat app entirely outside the portal; the portal has no way to know whether they actually finished joining.
4. If they do not want to see the reminder again, they dismiss the card.

## Rules and edge cases

- There is no automatic way to check whether a specific person actually joined the chat app, unlike a more heavily tracked messaging tool the team might also use. Some chat apps' own programming interfaces only let a person check their own membership, not a mentor check the whole roster at once. So this card is a one-way invitation with no read-back of who joined.
- Dismissing the card is remembered per browser, not per account. The same person switching devices, or clearing their browser's storage, sees the reminder again. This is a known rough edge, not a bug.
- The invite code and the QR code are simple fixed values updated by hand whenever the chat group itself is recreated; there is no admin screen for rotating them.
- A future version could turn this into an actual checklist item a mentor marks complete after confirming membership by eye, rather than a card that just dismisses itself, if that level of tracking is ever wanted.

## What it needs to remember

Nothing server-side about who has joined. The only thing remembered is, on the
viewer's own device, whether they chose to dismiss the card.

## What the screen looks like

```
+--------------------------------------------------+
| Join the team chat app                       [x] |
|                                                    |
| Stay in the loop with day-to-day team messages.   |
| [ Join now ]     Invite code: ABC-123  [Copy]     |
|                                     [QR code image]|
+--------------------------------------------------+
```

## How to check it works

- [ ] Visit a student dashboard and confirm the join card appears with a working join link, a copyable code, and a QR code.
- [ ] Dismiss the card, reload the page, and confirm it stays hidden.
- [ ] Open the dashboard in a private browsing window (or clear that browser's storage) and confirm the card reappears (it should NOT stay hidden forever with no way to bring it back on a fresh browser).

## Related

- staff-slack-sync-digest.md
