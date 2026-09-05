# Starter prompt: The Pearadoc (outreach and impact history)

Copy everything below the line into your AI coding tool as your first message,
in a new empty folder. Attach the files it names. Edit the parts in square
brackets first.

---

I want to build an outreach and impact history site for my FIRST Robotics
Competition team: every outreach event with its date, category, and people
reached; every team we have helped and how; every robot we have built; all
searchable from one box, with an edit log and a list of incomplete records.
Our awards team will use it to write Impact Award submissions. I am [not a
programmer / a beginner / an experienced developer], so explain choices in
plain language and give me a recommendation whenever you ask me something.

I am attaching:

- `README.md`: the concept of the site we are copying. Read it first.
- `roles-and-access.md` and `data-model.md`.
- `shared/quality-bar.md`: the standard to hold yourself to.
- [`shared/hosting-and-costs.md`: same free services as the original.]

About my team: [team number and name], [N] seasons of history. Our history is
currently in [a spreadsheet / documents / nowhere], and I [do / do not] want a
one-time import from it.

This tool will be [standalone with its own sign-in / one of several tools
sharing our portal's sign-in; see `shared/accounts-and-single-sign-on.md`].

What I want from the README's features: [keep all / list]. Things we do
differently: [list, or "nothing yet"].

How I want to work:

1. Before writing any code, ask me every question you need answered, in one
   batch, recommendation first. Include our event categories and what counts
   as "a team we assisted."
2. Then write a short plan and a context file (`CLAUDE.md` or your tool's
   equivalent) with our decisions and these rules: never deploy or push to the
   live site without asking me; never put personal information in docs, commit
   messages, or your memory; never use em dashes; secrets in a local
   environment file that is never committed; update the context file whenever
   we decide something.
3. Build one feature at a time from the files I attach: events, teams
   assisted, search, editing with the edit log, then the rest. After each,
   give me its "How to check it works" list and wait.
4. Write tests for every rule in each feature file's "Rules and edge cases"
   section, and set up git hooks so tests run before every commit.
5. Use made-up events and team numbers (five digits, starting with 99) until I
   say otherwise.

Stack: [Next.js, Supabase, Vercel like the original / you choose and tell me
why]. Database access only from server code. The one-time importer must
refuse to run once any record has been edited on the site.

Start by asking your questions.
