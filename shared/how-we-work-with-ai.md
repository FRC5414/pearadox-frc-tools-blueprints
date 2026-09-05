# How we work with AI

One mentor and AI coding agents built all seven tools over one summer and
fall. The AI wrote nearly all of the code. What made the result trustworthy
was not the model; it was a set of working practices, most of them learned by
getting burned. This is that list. The examples name Claude Code because that
is what we used; every practice transfers to any agentic coding tool.

## 1. Write the context down, once, where the AI reads it every session

Treat the AI like a capable volunteer who shows up with **zero memory** every
time. Every repo has a context file (Claude Code reads `CLAUDE.md`
automatically) that says what the project is, how it deploys, what the gotchas
are, and what the AI may never do. A workspace-level file carries the rules
that apply to every project.

The standing instruction that makes this work: **when you change code, update
the doc in the same task.** Session 40 is then as effective as session 4, and
a different tool or a human could pick the project up cold.

## 2. Write the "never" rules first

Decide up front what the AI may never do on its own, and put it in the context
file:

- Never push to production without asking (a push deploys). We loosened this
  later for routine fixes, after months of trust and with a written self-check
  the agent runs before every push; the robot code repo never got that
  permission.
- Never put student or parent information in docs, commit messages, or the
  AI's own memory files.
- Never write secrets anywhere tracked by git.
- Never use em dashes (our maintainer's preference; also, students can spot
  AI-written copy by them).

The human controls releases and standards. The AI does the labor.

## 3. Match the model to the job

AI tools sell models at several price points. The expensive one is not the
right one for most work.

- **Cheap models for exploring and mechanical work**: searching a codebase,
  listing what exists, sweeping for a pattern, drafting docs from existing
  docs. This whole repository's feature files were drafted by cheaper models
  working from the private repos' documentation.
- **The best model for design**: cross-app changes, anything touching student
  data or sign-in, new-app architecture, debugging with subtle failure modes,
  audits where a single miss is expensive. It writes a spec.
- **A mid-tier model to build to the spec.** A good spec turns implementation
  into pattern-following, and pattern-following does not need the best model.

The split we use most: **the expensive model designs, writes the spec into the
backlog, then stops and asks** whether to keep going, switch models, or hand
off to a fresh session. Spec first makes every answer cheap. We also told the
expensive model to ask, at the start of a session, whether a routine request
should really be running on it.

## 4. Keep docs small and feature-shaped, so agents never explore

An agent that has to read the whole codebase to understand one feature burns
money and gets things wrong. So:

- One doc per feature, a few hundred lines at most, with a table of contents.
- A build record per shipped item saying what was decided and why.
- The context file stays short and navigational; detail lives in on-demand
  docs it points to.
- Agents read the one relevant doc, not the folder.

This repository is shaped the same way for the same reason: attach one feature
file at a time.

## 5. Split "what is left" from "what we built"

Two folders per repo: a backlog (only work that is not done, one file per
item) and an implemented log (only work that is done, with the decisions).
When an item finishes, its file moves. When half finishes, it splits. The rule
that took longest to learn: **never write git or deploy status into a doc**
("pending push", "SQL not yet run"). Git answers those questions in one
second and is never stale; a doc saying it is wrong within a week, and we found
nineteen files that proved it. Details in
[documentation-habits.md](documentation-habits.md).

## 6. Encode agreements as tests, not prose

Anything two apps must agree on (the sign-in cookie format, which app owns
which tables, the wording rules for student-facing changelogs) is guarded by a
test that lives in every affected repo with the same fixture. A rule in a
document is a suggestion to an AI; a failing test is a wall.

Git hooks run type checks and tests before every commit and the full
production build before every push. The AI cannot skip the checks by
forgetting. (A cache keyed on the working tree means a check whose exact tree
already passed is skipped, so running them by hand is not wasted.)

## 7. Verify reality, not the AI's story

AI output is confident whether or not it is correct.

- A written quality rubric ([quality-bar.md](quality-bar.md)): "it works" is
  one fifth of "it ships".
- **Probe before you build.** One evening of throwaway scripts on the school
  network told us the firewall blocks generic hosting domains, which changed
  the whole deployment plan before a line of the kiosk was written.
- Check ground truth: `git status` and a live database query, not a status
  line in a doc.
- Frameworks move faster than training data. Our repos start with "this is not
  the version you know; read the shipped docs in the installed package before
  writing code." Without that, the AI wrote last year's idioms every time.

## 8. Pitfalls we hit so you can skip them

- **Silent data truncation.** The database API caps every query at 1000 rows
  and drops the rest quietly. AI-written code looked right, passed review, and
  silently corrupted a training progress grid in production. Test boundaries,
  not just the happy path.
- **Silent deploy failures.** The free hosting plan only builds pushes from a
  specific commit author; the wrong author looks like a successful push and
  nothing deploys.
- **Doc drift.** Status markers rot in days. Docs are for durable facts.
- **Blast radius.** One shared database is great for single sign-on and
  terrible if an agent with the admin key gets sloppy. Ownership tests are the
  mitigation; a development copy with anonymized data is the better one.
- **Parallel agents in one folder.** Several agents editing the same working
  tree collide. Give each its own copy of the repo, have agents commit but not
  push, and let one orchestrator review and merge.
- **Long sessions.** The main cost driver. One feature per session; when the
  work pivots, finish the docs and start fresh. The backlog files are the
  handoff.
- **Questions buried in prose.** An agent that mentions a concern in paragraph
  four of its output has not asked anything. Make it stop and ask, with the
  recommendation first, at the start of the task.

## 9. The mentor's job

It shifts from writing code to setting standards, reviewing, and controlling
releases. Most mentors already have that job description. Start with a context
file, even if it is ten lines, and grow it every session. Log every gotcha the
moment you hit it. Your context file becomes the institutional memory FRC teams
famously lose when seniors graduate.
