# Fee and waiver verification

**Who uses it:** mentors, admins
**Part of:** Team Portal
**Builds on:** requirements-engine.md

## Why it exists

Some membership requirements are not something a student submits online, they are
paperwork or payment a mentor has to confirm in person or by hand: a signed liability
waiver, a paid fee. Marking any manual requirement complete is normally an action reserved
for a small group of trusted mentors, but a team often wants to let, say, the mentor who
handles money check off fee payments without also handing that person the ability to
override every other requirement on the team. This feature lets that kind of narrow,
task-specific trust be granted on its own.

## What it does

- A hand-checked requirement (one a mentor marks complete themselves, rather than something
  a student submits) can optionally be tagged with a category, such as "fee" or "waiver."
- A mentor can be granted permission to verify just one category, without being given the
  broader ability to mark every requirement complete.
- A mentor with the broad "verify anything" permission, or an admin, can still check off any
  hand-checked item regardless of category.
- A hand-checked item with no category assigned can only be marked by someone with the
  broad permission, since there is no narrower bucket for it to belong to.
- The checklist and progress views a mentor already uses to mark requirements complete (see
  `requirements-engine.md`) simply hide the checkbox for items a given mentor is not allowed
  to verify, rather than showing an error.

## How it flows

1. An admin sets up a requirement that needs a mentor to confirm it by hand (a fee, a
   waiver), and tags it with the matching category.
2. The admin grants a specific mentor the narrower permission for that category, instead of
   the broad "verify anything" permission.
3. That mentor visits a student's page and sees a normal checkbox next to any requirement
   in their allowed category, and no checkbox at all next to requirements outside it.
4. The mentor checks it off once the payment or paperwork is actually confirmed; the
   requirement now shows complete everywhere else in the system, exactly like any other
   completion.

## Rules and edge cases

- **A category is a label on the requirement, not a separate kind of item.** Under the hood
  it behaves exactly like any other hand-checked requirement; the category only changes who
  is allowed to check it off.
- **Permission checking always happens on the server, not just by hiding a button.** Hiding
  the checkbox in the interface is a convenience; the real enforcement has to reject the
  action if it is attempted by someone without the right permission, even if they somehow
  reach the action directly.
- **The broad permission is a strict superset, never a separate path.** Anyone with it can
  do everything every narrower category permission can do, so granting it is equivalent to
  granting every category at once, current and future.
- **An admin can always verify anything**, the same as with every other permission in the
  system, so there is never a case where a mentor-only category permission locks out the
  team's own admins.
- **A category with nobody granted to verify it just means nobody can check that item off
  yet**, not an error. The fix is granting the permission to someone, not a special code
  path.

## What it needs to remember

Nothing beyond what a hand-checked requirement already tracks (see `requirements-engine.md`
for the requirement and completion record shape): an optional category label on the
requirement, and, per mentor, which narrow verification permissions (if any) they hold in
addition to whatever broader role they have.

## What the screen looks like

The category permission has no dedicated screen of its own; it changes what a mentor sees
on the same per-student checklist everyone uses.

```
+--------------------------------------------------------+
| A. Lovelace - Requirements                                |
+--------------------------------------------------------+
| [x] Liability waiver signed          (waiver)           |
| [ ] Program training                                    |
| [ ] Team fee paid                    (fee, hidden for   |
|      a mentor without fee permission)                   |
+--------------------------------------------------------+
```

## How to check it works

- [ ] Grant a mentor only the "verify fees" permission and confirm they can check off a
      fee-tagged requirement.
- [ ] Confirm that same mentor does NOT see a checkbox for a waiver-tagged requirement, or
      for an untagged hand-checked requirement.
- [ ] Confirm a mentor with the broad verify permission can check off both fee- and
      waiver-tagged requirements.
- [ ] Negative check: attempt the verify action directly (not through the interface) as a
      mentor without the matching permission and confirm the server rejects it, rather than
      only the button being hidden.

## Related

- `requirements-engine.md`: the requirement and completion model this builds on.
- `../roles-and-access.md`
