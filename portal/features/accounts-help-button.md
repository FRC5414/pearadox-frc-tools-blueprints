# The in-app help button for students

**Who uses it:** students
**Part of:** Portal
**Builds on:** nothing

## Why it exists

Students get no formal training on how to use these tools before they're
expected to, unlike staff who tend to pick things up informally from each
other. A small, consistent way to explain "what is this page for" needed to
exist without turning every page into a wall of instructions for the many
people who already know exactly what to do.

## What it does

- A small "Help" button sits on student-facing pages that could use a bit
  of explanation.
- Clicking it opens a short panel (a sheet sliding up from the bottom on a
  phone, a centered box on a larger screen) with page-specific guidance:
  what the page is for, what to do on it, and what happens next.
- The panel closes by tapping its close control, tapping outside it, or
  pressing Escape.
- Every page's help content lives together in one shared place across the
  whole app, so the wording can be reviewed all at once for a consistent
  style: plain sentences, nothing that assumes technical knowledge, and no
  hardcoded dates that would quietly go stale.
- The same visual component is reused everywhere a help button appears,
  rather than each page building its own popup.

## How it flows

1. A student is unsure what a page is asking of them.
2. They tap the small "Help" button, usually near the top of the page.
3. They read short, plain-language guidance specific to that page.
4. They close it and continue.

## Rules and edge cases

- Help content is written for someone who has never seen the underlying
  system and never will: no technical terms, no internal names for
  anything.
- Help text never names a specific date (a deadline, a season), because
  that same text keeps showing up unchanged the following season and would
  quietly become wrong.
- When a page's behavior changes, its help content is expected to be
  updated in that same piece of work, not treated as a separate follow-up
  task that might never happen.
- The button appears only on pages likely to actually need it; not every
  single page needs one.

## What it needs to remember

For each page that has one: a short title and a small number of brief text
sections making up that page's help content.

## What the screen looks like

```
Page (top-right corner):        [ ? Help ]

+--------------------------------------------------+
| About this page                             [ X ] |
+--------------------------------------------------+
| Short paragraph: what this page is for.            |
|                                                    |
| What to do:                                        |
| - Step or tip in plain language.                   |
| - Another one.                                     |
+--------------------------------------------------+
```

## How to check it works

- [ ] Open a page with a help button as a student and tap it: the panel
      opens with guidance specific to that page.
- [ ] Tap outside the panel, or press Escape: it closes.
- [ ] **Should NOT work:** the help panel's wording should never assume the
      reader has seen any code, technical documentation, or internal
      terminology.

## Related

- [accounts-tools-page.md](accounts-tools-page.md)
- [accounts-registration.md](accounts-registration.md)
