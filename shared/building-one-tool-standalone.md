# Building one tool without the portal

Six of the seven tools were built to lean on the portal for sign-in, the
roster, permissions, standing, and the event registry. You do not have to
build the portal to have one of them. This file says what each tool borrows
and what to tell your AI to replace it with.

## What a sibling tool borrows from the portal

| Borrowed piece | What it is | Standalone replacement |
|---|---|---|
| Sign-in | The portal's cookie, verified by the tool | The database vendor's built-in sign-in (email and password, or Google), or the tool's own simple accounts |
| Roster | The shared account table: who is on the team, their role | The tool's own people table, or an import from a spreadsheet of names and roles |
| Permissions | Labels on the shared account, granted in the portal and on the tool's roster page | The same idea, entirely inside the tool: a role plus a list of labels per person |
| Standing | Whether a student is a member in good standing this season | Drop it, or a simple active flag a mentor toggles |
| Event registry | The portal's list of recurring events (used by the media library, The Pearadoc, and the scheduler) | The tool's own list of events, editable by staff |
| Roster photos | Portal-managed photos shown on the kiosk | The kiosk's own photo upload, or no photos |
| Student help copy and "what's new" | The portal's Tools page aggregates each tool's changelog | Skip, or keep a changelog page inside the tool |

## Per tool

- **Grants Tracker**: needs sign-in and a roster of who may edit. Nothing
  else. The easiest standalone build.
- **Parts Tracker**: needs sign-in, a roster (designers, fabricators,
  mentors), and file storage. Guest links already work without accounts.
- **Competition Scheduler**: needs sign-in and a roster with roles (student,
  mentor, parent). It reads the portal's interest polls to seed role
  preferences and the portal's event sign-ups to build a roster; standalone,
  leads enter those by hand or import a spreadsheet. The companion page for
  members already works with no sign-in (a link per event).
- **Media Library**: needs sign-in for the internal library and Google Drive
  for files. Event tags are validated against the portal's registry; standalone,
  keep an event list inside the library. The public gallery needs no sign-in.
- **The Pearadoc**: needs sign-in and an editor role. Event records link to the
  portal's registry; standalone, The Pearadoc keeps its own series list (it did
  originally). The photo strip needs the media library; drop it or keep it.
- **Attendance Kiosk**: needs a roster of students to sign in, which is the
  portal's most important job. Standalone, the kiosk needs its own roster
  import and an admin page to manage it, and you lose the automatic link to
  requirements and hours. Consider building the portal's account core first if
  attendance is your goal.
- **The Portal** itself is the account system; there is nothing to make it
  standalone. Build its account core first and add areas one at a time.

## Degraded modes we already handle

Each tool is written to degrade rather than crash when a portal piece is
missing, because the tools launched at different times:

- If the event registry is unreachable, the media library's event tag picker
  shows nothing new but existing tags still display.
- If standing cannot be read, students get in (fail open).
- If the portal's changelog feed for a tool is down, the Tools page shows
  "changes unavailable" for that one card.

Ask your AI to keep that attitude: a missing integration disables a feature,
never the page.

## What to tell your AI

- "Build this tool standalone. Use [the vendor's built-in sign-in / simple
  email and password accounts]. Keep a people table with a role and a list of
  permission labels. There is no external portal."
- "Where the feature files mention the portal's roster, standing, or event
  registry, replace them with the tool's own tables and a staff-only admin page
  to edit them."
- If you might add the portal later: "Keep sign-in and roster lookups behind
  one small module so they can be swapped for a shared sign-in later."
