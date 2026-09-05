# One-time spreadsheet import

**Who uses it:** whoever sets the tool up (mentor or admin, once)
**Part of:** The Pearadoc
**Builds on:** nothing

## Why it exists

Years of history already existed in a spreadsheet before this site did.
Rebuilding it by hand would have thrown away real data and made nobody want
to switch. The answer was a one-time importer: read the whole spreadsheet
once, translate it into the site's own records, and then retire the
spreadsheet as the source of truth.

## What it does

- Reads an exported spreadsheet and creates matching records for every
  document, event, team, assist, robot, and contact it finds.
- Splits a spreadsheet column that mixed several ideas together (like a
  "how we helped" text field that was really several different kinds of
  help) into clean, separate categories, while keeping the original wording
  too, so nothing is lost.
- Writes anything it cannot confidently understand (an unreadable date, an
  unrecognized category, a cost written as text) to a report instead of
  silently guessing.
- Can be run again safely before anyone has used the site's own editing
  tools, replacing everything with a fresh copy of the spreadsheet.
- Refuses to run once a single edit has been made through the site itself,
  specifically to avoid silently wiping out real work with old spreadsheet
  data.

## How it flows

1. Before launch, whoever is setting up the site runs the importer once as
   a rehearsal, reviewing the report of anything it could not parse.
2. Spreadsheet issues get fixed and the importer runs again as many times
   as needed, since nothing has been hand-edited on the site yet.
3. Once the site goes live and anyone makes their first edit through the
   site's own forms, the importer permanently refuses to run again,
   protecting that hand-edited work.
4. From that point on, the site itself is the one place records get
   updated. The spreadsheet is retired.

## Rules and edge cases

- The importer completely replaces every record it manages on each run, up
  until the safety switch above trips; it is not designed to merge in
  edits, only to do a fresh, one-time load.
- A hidden reference some rows carried over from spreadsheet formulas is
  kept on imported records purely as a breadcrumb back to where they came
  from; nothing in the site displays or relies on it.
- A category or kind of help that does not exist yet needs to be added to
  the site's fixed vocabulary before the importer can use it; it never
  invents a new one on its own.
- This step happens once per team, not on an ongoing basis; after go-live,
  this whole feature is essentially retired.

## What it needs to remember

Nothing of its own; it only writes into the records already described in
the other feature files.

## What the screen looks like

A one-time command-line step, not a page inside the app.

```
$ run the importer in "rehearsal" mode
  -> reviews what it could not understand
$ fix the spreadsheet, run rehearsal again as needed
$ run the importer for real
  -> site now matches the spreadsheet, one time
$ from here on, edit through the site itself
```

## How to check it works

- [ ] Run the importer in rehearsal mode against a sample spreadsheet: it
      reports problems instead of guessing at them.
- [ ] Run it for real, then try running it again after making one edit
      through the site: it refuses and explains why.
- [ ] Confirm a record created by an edit through the site (not the
      spreadsheet) survives a rehearsal run, since the importer already
      refused to run for real.

## Related

- `editing-and-maintenance.md`
- `../how-we-built-it.md`
