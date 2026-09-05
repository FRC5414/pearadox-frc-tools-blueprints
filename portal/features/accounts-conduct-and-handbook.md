# Code of Conduct and handbook, viewable anytime

**Who uses it:** students, parents, staff (anyone signed in)
**Part of:** Portal
**Builds on:** [accounts-sign-in.md](accounts-sign-in.md)

## Why it exists

The code of conduct used to live only inside the registration paperwork,
right next to the checkbox agreeing to it, with no way to come back and
re-read it afterward. The team's broader handbook existed as its own
separately hosted document with no link from the portal at all. Both are
reference material people reasonably want to check again well after signing
up, not just once during onboarding.

## What it does

- A standalone page shows the full code of conduct, reachable at any time
  by anyone who is signed in, not just during registration.
- The exact same text shown on that standalone page is also the text shown
  inline (next to the agreement checkbox) on every registration and
  re-enrollment form, kept in one place so the two copies can never quietly
  drift apart from each other.
- A link to the team's separately hosted handbook document sits right next
  to the code of conduct link in the navigation.
- Both links appear in a signed-in student's normal navigation and in a
  short reminder line on their dashboard.
- The conduct page has no role restriction once someone is signed in: a
  student, a parent, and a staff member all see the identical content.
- Both pages are viewable independent of where someone is in onboarding.
  A student who hasn't finished their profile, or a parent whose link is
  still awaiting approval, can still open and read them.

## How it flows

1. A signed-in student or parent clicks "Code of Conduct" (or "Team
   Handbook") from their navigation or dashboard.
2. The conduct page shows the same text used in the registration forms; the
   handbook link opens the externally hosted document in a new tab.
3. There's nothing to submit here; it's read-only reference material, and
   leaving requires no action.

## Rules and edge cases

- The acknowledgment checkbox on the registration forms deliberately keeps
  its own inline copy of the text rather than just linking out to the
  standalone page: the checkbox needs to sit directly beside the exact text
  being agreed to at the moment of signing up, and those forms happen
  before someone has a full account to sign into a login-gated page with.
- Because the standalone page requires being signed in, it isn't offered as
  a link from the pre-account registration forms. That's an accepted
  trade-off, not an oversight.
- Staff who aren't also parents don't get a permanent navigation link, to
  avoid cluttering a mostly student- and family-facing reference, but the
  page still works for them if they go to it directly.
- The handbook link simply points at wherever the team has published that
  document. The portal itself doesn't store or host its content, so
  updating the handbook's wording never requires any change to the code.

## What it needs to remember

The code of conduct's text, kept in exactly one place and referenced
everywhere it's shown, and the current link to the externally hosted
handbook document.

## What the screen looks like

```
+--------------------------------------------------+
| Code of Conduct                                    |
+--------------------------------------------------+
| [ full text of the code of conduct ]               |
+--------------------------------------------------+

Navigation:
  Code of Conduct
  Team Handbook (opens in a new tab)
```

## How to check it works

- [ ] While signed in as a student, open the conduct page from navigation
      without touching registration at all: the full text displays.
- [ ] Click the handbook link: the external document opens.
- [ ] **Should NOT work:** a parent whose link to their student is still
      pending approval should still be able to open both pages, since they
      are reference material, not gated by onboarding status.

## Related

- [accounts-registration.md](accounts-registration.md)
- [accounts-sign-in.md](accounts-sign-in.md)
