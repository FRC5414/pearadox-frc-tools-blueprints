# Shop and team computer sessions

**Who uses it:** staff start and end sessions; the machine itself then acts as a fabricator or as a submitting station
**Part of:** Parts Tracker
**Builds on:** [run-operations.md](run-operations.md), [submit-a-part.md](submit-a-part.md)

## Why it exists

A shop computer and a shared design-lab computer both get used by whoever
walks up, all day. If the normal way to use this tool, signing in with a
personal account, were the only way, someone's personal login would end up
sitting open on that machine, letting the next person act as them
everywhere across the whole set of team tools, not just here. This feature
gives a shared machine its own narrow, revocable identity instead, so a
personal login never has to sit open on it.

This tool implements one example of a pattern this team uses on several
shared machines (a media library upload station and an attendance kiosk
both use a version of it too). **See `shared/` for the general pattern**;
this file describes it from the parts tracker's point of view only.

## What it does

- A staff member starts a session on a shared machine, once, by standing at
  it, signing in as themselves, and turning that machine into either a
  "shop" machine or a "team" machine; doing this signs the staff member's
  own personal login out of that browser in the same step.
- A shop-type machine can run the shop queue (start, finish, skip, and
  reopen steps; edit routing; attach files to a part) exactly like a person
  with the fabricator role, but it can never submit a brand new part.
- A team-type machine can submit a brand new part, but only after a
  required "who is this from" name is picked from the team roster; it
  cannot run any shop step, cannot edit any part including the one it just
  submitted, and cannot reach any staff page.
- Every session shows up on a staff list with a label, so multiple machines
  can be told apart, along with when it started, who started it, when it
  was last used, and a Revoke button.
- A machine can also end its own session from a small indicator in its own
  navigation area.
- Sessions expire on their own after a set number of days even if nobody
  revokes them by hand.

## How it flows

1. A staff member walks up to the shared computer, signs into the team's
   shared account system as themselves, and opens the roster page.
2. They choose "shop machine" or "team machine," type a label, and confirm;
   their own login on that browser is now gone, replaced by the machine's
   own identity.
3. From then on, anyone using that machine acts as the machine, not as
   whoever's own account it might otherwise be.
4. On a team machine, a student picks their own name from a required list
   before submitting a part; the part is recorded as coming from that
   PERSON, with the machine's name noted alongside it.
5. Staff can end any session from anywhere, at any time, from the same list
   they started it on.

## Rules and edge cases

- **A shared-machine session names who submitted something, but it does not
  verify it. Say this plainly wherever it is documented.** Nothing stops a
  student from picking a different student's name on a team machine. This
  is attribution, not authentication, and it is still a real improvement
  over the alternative, a personal login left open, which gives the next
  person full access as that person, just not a guarantee.
- The name picker never remembers a previous answer and is never
  pre-filled; a remembered "last person" is exactly how the wrong name ends
  up on a record.
- The name picker only offers current members in good standing, plus staff,
  so a graduated or currently held-back member cannot be selected by
  accident.
- If both a shared-machine session and someone's personal login exist in
  the same browser at once, the shared-machine identity always wins for
  every action; there is only ever one acting identity per request.
- A shared machine's own secret key for proving its identity is never the
  same secret the wider team login system uses; a machine credential that
  leaked would otherwise be usable everywhere else across the whole set of
  team tools, and keeping it separate contains the damage to this one tool.
- The machine's identity token only ever reaches this one tool's own
  address; it is never sent anywhere else, and no other team tool can read
  or honor it.
- A shared machine that submits a part is only allowed to attach that same
  part's own drawing files, and only for a short window right after
  submitting; after that window, or for any other part, it is refused, on
  the reasoning that files change what actually gets cut and deserve the
  same attribution rule as the part itself.
- A revoked or expired session locks the machine out immediately on its
  next action; the machine shows a plain "session ended, ask a mentor"
  screen rather than silently acting as nobody.
- This is a different, narrower thing than a full personal login: a team
  that wants stronger proof of who is really at the keyboard, such as a
  personal PIN, should treat that as a bigger, separate feature, not an
  extension of this one.

## What it needs to remember

For each shared-computer session: a label, whether it is a "shop" or "team"
kind, who started it and when, when it was last used, when it expires, and
whether it has been revoked, and by whom. For a part submitted through a
team-type session, which session it came through, alongside who was
actually picked as the submitter.

## What the screen looks like

```
+--------------------------------------------------+
| Shared computers                                   |
+--------------------------------------------------+
| Label          Kind   Started    Last used  [ ]    |
| Router PC      Shop   Sep 3      2 min ago  Revoke  |
| Design lab 3   Team   Sep 3      1 hr ago   Revoke  |
+--------------------------------------------------+
| Label: [________]  ( ) Team  ( ) Shop  [ Start ]   |
+--------------------------------------------------+
```

## How to check it works

- [ ] Starting a shop-type session on a machine signs out any personal
      login that was open on that browser in the same step.
- [ ] A team-type machine cannot submit a part without a name chosen from
      the picker.
- [ ] A shop-type machine cannot reach the submit page at all.
- [ ] Revoking a session from the staff list locks that machine out on its
      very next action, without anyone touching the machine itself.
- [ ] Neither machine type can reach any staff-only page, such as the
      roster, subsystem management, deletes, or overrides.

## Related

- [run-operations.md](run-operations.md)
- [submit-a-part.md](submit-a-part.md)
- [../roles-and-access.md](../roles-and-access.md)
- [guest-links.md](guest-links.md)
