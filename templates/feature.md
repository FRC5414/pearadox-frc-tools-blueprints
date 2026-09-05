# Feature name

**Who uses it:** students / parents / mentors / admins (list the ones that apply)
**Part of:** Tool name
**Builds on:** links to other feature files this one assumes, or "nothing"

## Why it exists

One short paragraph. What problem the team had, what they did before this
existed (a spreadsheet, a Slack channel, a paper form), and what changed.

## What it does

- One behavior per bullet, written the way a user would experience it.
- Aim for five to ten bullets. If you need more, this is two features.

## How it flows

1. Numbered steps from the user's point of view.
2. Say what each role sees at each step when roles differ.
3. End with what happens next (a notification, a status change, a record).

## Rules and edge cases

- The decisions that took thought, with the reason when it matters.
- The things an AI would get wrong by default if nobody told it.
- Time zones, deadlines, duplicates, what happens when someone leaves the team.

## What it needs to remember

Plain-language description of the data. "Each part request records who asked
for it, which machine it is for, the drawing file, and its current status."
No table or column names.

## What the screen looks like

Two to four sentences, then a text wireframe in a code block:

```
+--------------------------------------------------+
| Page title                          [Primary btn] |
+--------------------------------------------------+
| Filter | Filter | Search...                       |
+--------------------------------------------------+
| Row: main label          status    action links   |
| Row: main label          status    action links   |
+--------------------------------------------------+
```

## How to check it works

- [ ] Acceptance checks a non-technical person can run by clicking around.
- [ ] Include at least one "should NOT be able to" check.

## Related

- Links to sibling feature files, the data model, or a shared doc.
