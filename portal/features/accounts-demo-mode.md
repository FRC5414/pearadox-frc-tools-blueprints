# Demo mode

**Who uses it:** admins
**Part of:** Portal
**Builds on:** [accounts-sign-in.md](accounts-sign-in.md)

## Why it exists

The team occasionally shows the portal on a projector: to judges, at
outreach events, or in a screen share. Doing that with real names, contact
details, and family notes visible on screen isn't acceptable, but building
an entire separate fake copy of the site just for demos would be wasted
effort that constantly drifts out of date. A single toggle that safely
hides personal information for one browser, without touching real data,
solves this cheaply.

## What it does

- An admin turns on demo mode for their own browser only.
- While it's on, personal information is replaced everywhere with a safe
  stand-in: names shorten to a non-identifying snippet, ID numbers and
  phone numbers keep only their last couple of digits, email addresses are
  masked to a shape like one letter plus the domain, and clearly sensitive
  free text (medical notes, safety notes, financial notes) shows a
  placeholder instead of its real content.
- Photos of team members never render while demo mode is on; a generic
  placeholder shows instead.
- The whole site becomes read-only while it's active: nothing can be saved,
  submitted, or changed, so an accidental click during a live demo can't do
  any damage.
- A small floating indicator stays visible the entire time as a reminder
  that demo mode is on.
- General, non-personal text (quiz questions, task descriptions) stays
  visible as usual, since a demo needs to show the tool actually working,
  not an empty shell.
- Turning it off is one click, instantly restoring normal behavior for that
  browser.

## How it flows

1. An admin turns on demo mode from a button near sign-out.
2. A visible indicator confirms it's active.
3. Every page they visit now shows masked stand-ins instead of real
   personal details, and every save or submit action is blocked.
4. When done, they turn it off from the same indicator and everything
   returns to normal immediately.

## Rules and edge cases

- Masking happens in one shared place, right as data comes back from
  storage, so any screen built later automatically gets the same
  protection without needing its own logic.
- Masking only changes what's DISPLAYED, never what's being matched or
  searched for behind the scenes; a search still works against the real
  underlying values even though the results show a masked version.
- It only affects the browser that turned it on. No one else's session
  becomes read-only or masked at the same time.
- Demo mode should be turned on AFTER already signing in, not before:
  signing in while it's already active can bake masked values into that
  session. The practical rule is sign in first, then turn it on.
- A couple of narrow exceptions stay allowed even in read-only mode:
  signing out, and turning demo mode back off, so an admin can never get
  stuck in it.

## What it needs to remember

Nothing durable beyond a short flag tied to the admin's own browser, and a
maintained list of exactly which fields and data areas count as personal
enough to mask. That list gets a new entry any time a new kind of personal
data is added anywhere in the system.

## What the screen looks like

A header toggle to turn it on, and a floating status indicator with an exit
control while it's active.

```
+--------------------------------------------------+
| Header:  ...  [ Demo mode ]  [ Log out ]           |
+--------------------------------------------------+
| ... rest of the page, masked ...                   |
|                                                    |
|                      +---------------------------+ |
|                      | Demo mode: read-only  [Exit]| |
|                      +---------------------------+ |
+--------------------------------------------------+
```

## How to check it works

- [ ] Turn on demo mode and open a roster-style page: names, emails, and
      phone numbers all show in their masked form, and photos are replaced
      with a placeholder.
- [ ] Try to submit any form while it's on: the attempt is blocked with a
      clear message.
- [ ] Turn it off: normal, unmasked data returns immediately.
- [ ] **Should NOT work:** a different admin who has NOT turned on demo
      mode should see completely normal data at the exact same time.

## Related

- [accounts-view-as.md](accounts-view-as.md)
- [accounts-roles-and-permissions.md](accounts-roles-and-permissions.md)
