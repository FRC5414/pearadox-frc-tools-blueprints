# Start here: building one of these tools with an AI

This guide assumes you have never built software. If you have, skim it and go
to the tool folder you want.

## What you are about to do

You are going to describe a tool to an AI coding assistant, one feature at a
time, using the files in this repository as the description. The AI writes the
code, sets up the accounts, and deploys it. Your job is to decide what you
want, answer its questions, and click through the finished feature to check it
does what the file says.

This works because the hard part of building software is knowing what to build
and which details matter. These files carry that. The typing is the easy part
now.

## What you need

1. **A computer** you can install things on. Windows or Mac is fine.
2. **An AI coding tool that can work in a folder on your computer**, not just a
   chat window. Claude Code, Cursor, and GitHub Copilot's agent mode all do
   this. A plain chat window works for planning and for small fixes, but the
   build itself needs a tool that can create files and run commands. Expect to
   pay a monthly subscription; building a whole tool uses a lot of it.
3. **Free accounts** at GitHub (to keep your code), Vercel (to host it), and
   Supabase (the database). Your AI will walk you through creating each one
   when it needs it. Do not create them ahead of time unless you want to.
4. **Optionally, a domain name** for your team (about the price of a pizza per
   year). You can build and test without one. You need one before students use
   the tool from school, because school networks often block generic hosting
   addresses. See [shared/hosting-and-costs.md](shared/hosting-and-costs.md).

## Pick your first tool

Start small. Our recommendations, in order of how easy they are to build on
their own:

| If you want... | Start with | Why |
|---|---|---|
| The easiest win | [Grants Tracker](grants-tracking/) | Few users, simple data, no student privacy concerns beyond names |
| A shop that stops asking "where is my part?" | [Parts Tracker](parts-tracking/) | Self-contained, students love it, file uploads are the only tricky part |
| Fair competition schedules | [Competition Scheduler](event-scheduling/) | Self-contained, the generator is the interesting part |
| A photo library | [Media Library](media-library/) | Needs Google Drive setup; otherwise self-contained |
| Outreach history for awards | [The Pearadoc](pearadoc/) | Simple data, a one-time import of your existing spreadsheet |
| Better student drivers | [Driver Trainer](driver-trainer/) | Needs no database or accounts at all; the physics is the interesting part |
| Attendance | [Attendance Kiosk](attendance-kiosk/) | Needs a roster of students to sign in, so it wants the portal first |
| Everything, properly | [The Portal](portal/) | The biggest; build the account core first, then add areas one at a time |

Every tool except the portal was built to share the portal's sign-in. If you
build one tool alone, your AI will give it its own sign-in instead. That is
fine and normal; read
[shared/building-one-tool-standalone.md](shared/building-one-tool-standalone.md)
so you know what to tell it.

## The steps

### 1. Read the tool's README and decide what you actually want

Each tool folder starts with a `README.md` that explains the problem, who uses
the tool, and what it does, with pictures of the main screens (mockups with
invented data, so the look is real but the people are not). Read it as a
shopping list. Cross off features you do not need. Add the things your team
does differently. Write those changes down; you will paste them into your
prompt.

### 2. Open your AI tool in an empty folder

Make a new folder for the project and open your AI coding tool there. Do not
start inside this repository; the AI should create a fresh project.

### 3. Paste the starter prompt and attach the files

Every tool folder has a `START-PROMPT.md`. Copy its contents into your AI as
your first message. Then attach (or paste, or tell the AI the path to) these
files:

- The tool's `README.md`
- `shared/quality-bar.md` (this tells the AI what "done" means)
- `shared/hosting-and-costs.md` if you are going to use the same free services
  we did
- Your list of changes from step 1

Do **not** attach every file at once. Attach one feature file at a time when
you get to it. Keeping the AI's reading small is the single biggest thing that
keeps its work accurate.

### 4. Let it ask questions, then let it plan

The starter prompt tells the AI to ask you questions before building anything.
Answer them. If you do not understand a question, say so and ask it to explain
the choice and recommend one. Then have it write two things before any code:

- A short plan: what it will build in what order.
- A **context file** (Claude Code calls it `CLAUDE.md`; other tools have their
  own name) that records what the project is, the decisions you made, and the
  rules it must never break. This file is what makes your next session as good
  as your first. Every time you decide something, tell the AI to record it
  there.

### 5. Build one feature at a time

Attach one file from the tool's `features/` folder and say "build this". When
it says it is done:

1. Open the running app and go through the feature file's "How to check it
   works" list yourself. Click the buttons. Try the "should NOT be able to"
   checks.
2. Tell the AI what did not match. Be concrete: "the status did not change
   after I clicked finish."
3. When it passes, ask the AI to write tests for the rules in the feature
   file's "Rules and edge cases" section and to commit the work with a clear
   message.

Then attach the next feature file. The `features/README.md` in each tool folder
lists which features are core and which are nice to have; build the core ones
first.

### 6. Deploy early

After the first feature works on your computer, have the AI deploy it. It will
walk you through creating the Vercel and Supabase accounts and connecting them.
Deploying early means every later feature is tested where it will actually run.
Use made-up data until the tool is ready for real students.

### 7. Keep the habit going

- Tell the AI to update the context file at the end of every session.
- When you hit a problem that took an hour to figure out, tell the AI to write
  the lesson into the context file so it never happens again.
- Keep one folder of "what is left to do" and one of "what we built and why",
  the way this repository does. See
  [shared/documentation-habits.md](shared/documentation-habits.md).

## Rules that keep you safe

- **Never paste passwords, API keys, or student data into a chat.** Your AI
  tool will create a local file for secrets and keep it out of your code
  repository. If it ever prints a key back at you, tell it to stop and rotate
  the key.
- **Check your AI tool's data policy** before you put real student information
  anywhere near it. Team or business plans usually promise not to train on your
  data; consumer plans may not.
- **The AI does not deploy without you.** Tell it, in the context file, that it
  must never push to the live site without asking. A push deploys. You control
  releases; it does the labor.
- **Use fake data while building.** Real names go in only when the tool is
  finished, tested, and you have decided who can see what.
- **When the AI sounds confident, check anyway.** It fails confidently. The
  "How to check it works" lists exist so you do not have to trust it.

## What to expect

- A self-contained tool (grants, parts, scheduler): a few evenings to a couple
  of weekends, plus a few hours of tuning after students start using it.
- The portal: a summer, built area by area, if you want most of it.
- Money: your AI subscription, and the domain. Everything else we use is on a
  free tier at a team's scale.
- Frustration: some. The AI will occasionally build the wrong thing, forget a
  rule, or use last year's version of a library. The context file and the
  tests are how we made that rare instead of constant. Read
  [shared/how-we-work-with-ai.md](shared/how-we-work-with-ai.md) for the whole
  list of what we learned.

## When you are stuck

- Ask the AI to explain the problem "to someone who has never programmed" and
  to give you three options with a recommendation.
- Paste the exact error message. Never paraphrase an error.
- Start a fresh session. Long sessions get worse. The context file is what
  carries over.
- Open an issue on this repository if a file here is unclear or wrong. Other
  teams will hit the same thing.
