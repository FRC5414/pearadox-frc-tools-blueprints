# "View as" (staff preview of another person's screen)

**Who uses it:** admins (start it); mentors (continue one an admin started)
**Part of:** Portal
**Builds on:** [accounts-sign-in.md](accounts-sign-in.md), [accounts-roles-and-permissions.md](accounts-roles-and-permissions.md)

## Why it exists

Mentors regularly need to answer "why does this student's dashboard look
wrong" or "what does this parent actually see" without knowing that
person's password, and "just log in as them" is never an acceptable answer.
A built-in, admin-only way to see the site exactly as someone else sees it,
without being able to act as them, closes that gap safely.

## What it does

- An admin can pick any student, parent, or teacher and preview the site exactly as
  that person currently sees it: the same banners, the same nag messages,
  the same locked or incomplete states, all reflecting that person's real,
  current situation.
- A visible banner stays on screen the entire time, naming who is being
  viewed and, when useful, a short note explaining why their view looks
  unusual (an unverified email, an incomplete profile, and so on).
- The admin can look but not touch: any action that would normally save,
  submit, or send something on behalf of the viewed person is blocked, with
  a plain message saying the real person could have done it.
- Wherever a real sign-in would redirect straight into a form the person
  still needs to fill out, the preview shows an explanatory placeholder card
  instead of the live form, so the admin never lands inside someone else's
  half-finished submission.
- Ending the preview is available at any time from a single control.
- The menu, name, and role label shown are the previewed person's, not the
  admin's, so a parent preview shows the parent menu rather than a combined
  parent-plus-staff menu. Header controls that belong to the admin are hidden
  while previewing.
- **Previewing a teacher** lands on the teacher home and shows that teacher's
  school, roster scope, sign-ups, totals, and print page. The one teacher
  write (signing up and withdrawing) is blocked, and every button on the
  sign-up page is disabled under one notice.

## How it flows

1. An admin finds a student or parent on an admin screen and starts
   previewing them.
2. Every following page the admin visits renders exactly as that person
   would see it, with the identifying banner on top.
3. If the admin tries an action that would normally submit or save
   something, it's blocked with a clear explanation instead of failing
   silently or actually going through.
4. The admin ends the preview (or it expires on its own after a while) and
   returns to their own normal view.

## Rules and edge cases

- The guiding rule is **identical to look at, blocked to touch**: every
  display decision uses the person being previewed, and only the narrow set
  of actions that actually write data get blocked.
- An admin can't preview their own account; there's nothing to learn from
  that.
- Starting a preview is limited to admins. A page checking who's being
  previewed must check that BEFORE it checks the admin's own role, or an
  admin previewing a parent would still be treated as staff on parent-only
  pages, which defeats the whole point.
- **Starting and ending a preview do a full page load**, not a client-side
  navigation. The browser's in-memory page cache otherwise kept showing the
  previously viewed person's screen for a short while after switching. A test
  guards this.
- A teacher preview counts only when the real session is an admin and the target
  really is a teacher; a lingering student or parent marker leaves the teacher
  pages as they were.
- A preview expires on its own after a bounded amount of time, so it can't
  be forgotten and left running.
- A small number of write actions are deliberately allowed to go through
  even during a preview, specifically ones clearly tied to the ADMIN's own
  account rather than the viewed person's, so a leftover preview can't
  accidentally interfere with the admin's own unrelated activity.
- When building a new screen that renders differently by role, the rule is:
  never gate what's SHOWN on whether a preview is active; only gate the
  action that writes something.

## What it needs to remember

Nothing durable. Just a short-lived marker, tied to the admin's own browser
session, saying which person is currently being previewed.

## What the screen looks like

A banner strip pinned to the top of every page during a preview, plus
inline explainer cards standing in for any form the previewed person hasn't
finished.

```
+--------------------------------------------------+
| Viewing as: A. Student (email not verified)  [Exit]|
+--------------------------------------------------+
| [ the rest of the page, exactly as A. Student      |
|   would see it ]                                   |
+--------------------------------------------------+
```

## How to check it works

- [ ] Preview a student who hasn't verified their email: see the same
      verification reminder a real sign-in for that student would show.
- [ ] Try to submit a form while previewing: it's blocked with a clear
      explanation rather than going through or failing silently.
- [ ] End the preview: the admin's own normal view returns immediately.
- [ ] **Should NOT work:** nothing done while previewing should ever change
      the viewed person's actual data.

## Related

- [accounts-disable-account.md](accounts-disable-account.md)
- [accounts-teacher-accounts.md](accounts-teacher-accounts.md)
- [accounts-display-names.md](accounts-display-names.md)
- [accounts-demo-mode.md](accounts-demo-mode.md)
- [accounts-roles-and-permissions.md](accounts-roles-and-permissions.md)
