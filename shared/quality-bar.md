# The quality bar

Attach this file to every build session. It is the definition of "done" we
hold the AI to, written so you can paste it and say "hold yourself to this."

## The rubric

When judging whether a feature is ready for students to use, weigh it like
this:

| Category | Weight | What it means |
|---|---|---|
| Security and access | 30% | Every input checked on the server, public pages rate limited, no secrets in code, the right people and only the right people can do each thing |
| Error handling | 20% | When the database or an outside service fails, the user sees a clear message, not a broken page or a stack trace |
| Working functionality | 20% | The feature does what its file says, end to end, including the edge cases listed there |
| Testing | 15% | The rules in "Rules and edge cases" have automated tests, and the tests pass |
| Code quality | 15% | Logic lives in one place, not copied; pages stay small; a stranger could follow it |

A feature that works but checks nothing and handles no failures is one fifth
done.

## Standards, in the words we give the AI

- **Validate every input on the server.** Types, ranges, formats, not just
  presence. Return a specific message and the right status: bad input, not
  signed in, not allowed, not found, failed validation.
- **Rate limit anything reachable without signing in.**
- **No secrets in code, ever.** Environment variables only. Keep the existing
  sign-in and permission checks when adding pages.
- **Errors have one shape** (a single message field). Never show internals to
  a user. Log enough on the server to debug.
- **Business logic lives in a library folder, not in page or route handlers.**
  A route checks sign-in, parses input, calls the logic, formats the response.
  If the same logic appears twice, extract it.
- **Phones first.** Students and parents use phones. Every student- or
  parent-facing page must work at a narrow phone width: stacked layouts,
  tappable targets, no sideways scrolling. Admin pages must not break on a
  phone.
- **Same data, same everywhere.** When the same information shows on a
  student page, a parent page, and an admin page, a change to one applies to
  all in the same task. Prefer one shared component to three copies.
- **A test for every rule.** Core logic first, then the sign-in and validation
  behavior of each route, then the critical user flows. Tests must run and
  pass; none skipped or stubbed.
- **Type checks and tests run before every commit, and the production build
  before every push**, via git hooks. Never bypass them.

## For students who get no training

Nobody teaches students how to use these tools, so:

- **A help button on every student-facing page**, opening a few plain
  sentences: what the page is for, what to do, what happens next. One shared
  component, copy kept in one file, with a test that the copy has no dates
  and no em dashes.
- **A changelog students can read**, one entry per change they would notice,
  written for a 9th grader in one sentence under 140 characters, verb first:
  "You can now filter the library by event." No table names, no jargon, no
  security details (describe the outcome of a fix, never the weakness). Newest
  first. Entries only staff would notice are marked for staff, but the whole
  list is public, so nothing private goes in either.

## Two more habits

- **Ask "should this have a test?" on every change.** The answer is usually
  yes for logic and no for copy.
- **Ask "would a student notice this?"** If yes, it needs a changelog entry
  and probably a help-copy update in the same commit.
