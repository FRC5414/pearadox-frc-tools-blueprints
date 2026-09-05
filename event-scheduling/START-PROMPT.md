# Starter prompt: Competition Scheduler

Copy everything below the line into your AI coding tool as your first message,
in a new empty folder. Attach the files it names. Edit the parts in square
brackets first.

---

I want to build a competition-weekend shift scheduler for my FIRST Robotics
Competition team: leads set up an event's days, time slots, and roles; members
enter availability; the app generates a fair draft schedule; leads adjust and
publish; and every member reads their own shifts on a phone page that works
with no signal. I am [not a programmer / a beginner / an experienced
developer], so explain choices in plain language and give me a recommendation
whenever you ask me something.

I am attaching:

- `README.md`: the concept of the scheduler we are copying. Read it first.
- `roles-and-access.md` and `data-model.md`.
- `shared/quality-bar.md`: the standard to hold yourself to.
- [`shared/hosting-and-costs.md`: same free services as the original.]

About my team: [team number and name], about [N] people at a competition. Our
roles at an event are [pit crew, scouting, media, drive team, ...]. Our events
are [regionals / district events / offseason events with two robots].

This tool will be [standalone with its own sign-in / one of several tools
sharing our portal's sign-in; see `shared/accounts-and-single-sign-on.md`].

What I want from the README's features: [keep all / list]. Things we do
differently: [list, or "nothing yet"].

How I want to work:

1. Before writing any code, ask me every question you need answered, in one
   batch, recommendation first. Include our roles, our fairness rules (who
   must scout and how much), and slot length.
2. Then write a short plan and a context file (`CLAUDE.md` or your tool's
   equivalent) with our decisions and these rules: never deploy or push to the
   live site without asking me; never put personal information in docs, commit
   messages, or your memory; never use em dashes; secrets in a local
   environment file that is never committed; update the context file whenever
   we decide something.
3. Build one feature at a time from the files I attach: event setup,
   availability, the generator, the grid, publish, the companion page. After
   each, give me its "How to check it works" list and wait.
4. The generator's rules must each have a test. Set up git hooks so tests run
   before every commit.
5. Use made-up people until I say otherwise.

Stack: [Next.js, Supabase, Vercel like the original / you choose and tell me
why]. The companion page is a separate, tiny, offline-first site with one page
per event and no sign-in. Database access only from server code.

Start by asking your questions.
