# Pearadox FRC Tools Blueprint: notes for AI agents maintaining this repo

This repository is documentation only. It describes the team management tools
FRC Team 5414 (Pearadox) built for itself, in enough detail that another team
can hand these files to an AI coding assistant and build their own version. It
contains no code from those tools and never will.

The source systems are private. Every file here is a description of WHAT a tool
does and WHY it was designed that way, written for a reader who is not a
programmer and for the AI that reader will use to build with.

## Content rules (a public repo about private systems)

Never include:

1. **Personal information.** No names of students, parents, mentors, or
   volunteers. No emails, phone numbers, ID numbers, addresses, school or
   district names. No other teams' names or numbers. No sponsor, funder, or
   vendor-contact names. The team's own name and its public website are fine.
2. **Infrastructure identifiers.** No hostnames other than the bare team
   domain, no project ids, account names, region codes, repository URLs, IP
   addresses, DNS providers.
3. **Code-level identifiers from the source systems.** No table, column,
   bucket, route, cookie, header, environment variable, permission string,
   file, folder, or function names. Describe the idea in words: "each account
   carries a list of permission labels", not the column name. A reader's AI
   will pick its own names, and that is the point.
4. **Security specifics.** No default credentials, password rules, token or
   session lifetimes, code lengths, rate-limit numbers, device pairing
   mechanics, or anything from a security audit or backlog. Describe the
   pattern ("every public endpoint is rate limited"), never the numbers.
5. **Internal history that is not a lesson.** No incident timelines, outage
   dates, or who decided what. A lesson learned is welcome; a log is not.

Always:

- **Plain language.** A 9th grader should be able to follow every file. Define
  jargon on first use or link `shared/glossary.md`.
- **One feature per file, roughly 60 to 150 lines.** Small files let a reader
  load only what they need into an AI's context.
- **No em dashes anywhere.** Use commas, colons, periods, or parentheses.
- **Describe, do not report status.** These files describe each tool as it is.
  Open work goes in that tool's `limitations-and-backlog.md`, with no dates.
- **Invented data only in mockups.** People are named after historical
  scientists and engineers, teams use five-digit numbers starting with 99,
  organizations are "Example Aerospace" and the like. Every `previews/`
  folder says its images are illustrations, not screenshots.
- Vendor and product names (Next.js, Supabase, Vercel, Google Drive, Slack,
  Onshape, The Blue Alliance) are fine and useful.

## Layout

```
README.md              what this is, one paragraph per tool, our stack, honest limits
START-HERE.md          for the non-technical reader: how to build one of these with an AI
shared/                cross-cutting: accounts and SSO, the shared database, hosting, AI habits
templates/             the file shapes used here, for teams documenting their own tools
<tool>/README.md       the concept: the problem, who uses it, what it does, what it replaced; opens with a hero mockup, carries a gallery
<tool>/START-PROMPT.md a paste-in prompt for the reader's AI
<tool>/features/       one file per feature
<tool>/data-model.md   plain-language entities
<tool>/roles-and-access.md
<tool>/how-we-built-it.md
<tool>/limitations-and-backlog.md
<tool>/previews/       HTML mockups and their PNG renders, invented data only; indexed in previews/README.md
```

## Keeping it current

- The private repos are the truth and this repo lags them on purpose. When a
  tool gains a feature worth copying, add or update the feature file and the
  tool README's feature list in plain language.
- The maintainers keep a leak scanner outside this repo (its term list is
  itself sensitive). Run it on every change before committing, then read the
  diff as a stranger would.
- Feature files follow `templates/feature.md`. Keep the section order so a
  reader can compare features across tools.

## Preview images in READMEs

Every tool README embeds its mockups so a visitor sees the tool before reading
about it; `previews/README.md` stays the full index with the long descriptions.
The shape is identical in all seven tools (`parts-tracking/README.md` is the
reference):

- **Hero.** Right under the opening paragraph: the `01-` desktop render as a
  markdown image linking to its own PNG, then an italic caption ending
  "Mockup with invented data; [more screens](#what-it-looks-like) below."
- **Gallery.** A `## What it looks like` section directly after
  `## What it does`: a fixed disclaimer paragraph, a two-column markdown table
  of the remaining desktop renders in file order (image row, caption row, an odd
  leftover alone in the left cell), then every `-phone` render in one centered
  `<p>` at `width="200"` with a left-to-right caption. A tool with no phone
  renders omits that paragraph.
- **Landing page.** The root README shows each tool's hero at `width="720"`
  under the tool's heading, linking to the tool folder.
- Captions are one bold two- or three-word title and one sentence, plain
  language, no names of people, teams, or organizations (not even the invented
  ones). Adding a mockup means adding it to `previews/README.md` AND the
  gallery. An animated GIF of a flow drops into the same slot as a PNG.
- Phone renders are 390x844, desktop renders 1280x800. GitHub renders
  `width`, `align`, and `alt` attributes and drops everything else, so no
  `style` attributes.

## Follow-ups

- Animated mockups: none of the previews move. Short GIFs of one or two core
  flows per tool (scan in and out, submit a part, generate a schedule), rendered
  from the HTML mockups with invented data, would show the feel better than any
  still. They go in the hero or gallery slots described above.
