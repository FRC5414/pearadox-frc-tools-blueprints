# Starter prompt: Parts Tracker

Copy everything below the line into your AI coding tool as your first message,
in a new empty folder. Attach the files it names. Edit the parts in square
brackets first.

---

I want to build a parts fabrication tracker for my FIRST Robotics Competition
team's machine shop: designers submit parts with drawing files, fabricators
pick them up by machine and check off each operation, and everyone can see
where a part is. I am [not a programmer / a beginner / an experienced
developer], so explain choices in plain language and give me a recommendation
whenever you ask me something.

I am attaching:

- `README.md`: the concept of the tracker we are copying. Read it first.
- `roles-and-access.md` and `data-model.md`.
- `shared/quality-bar.md`: the standard to hold yourself to.
- [`shared/hosting-and-costs.md`: same free services as the original.]
- [`shared/shared-computers-pattern.md`: our shop computer will run the queue
  with nobody signed in.]

About my team: [team number and name]. Our machines: [router, mill, lathe, 3D
printers, laser, ...]. Our CAD part naming convention is [describe it, or "we
do not have one; suggest one"]. We [do / do not] use Onshape.

This tool will be [standalone with its own sign-in / one of several tools
sharing our portal's sign-in; see `shared/accounts-and-single-sign-on.md`].

What I want from the README's features: [keep all / list]. Things we do
differently: [list, or "nothing yet"].

How I want to work:

1. Before writing any code, ask me every question you need answered, in one
   batch, recommendation first. Include our machines, our operations list, and
   how files are stored.
2. Then write a short plan and a context file (`CLAUDE.md` or your tool's
   equivalent) with our decisions and these rules: never deploy or push to the
   live site without asking me; never put student personal information in
   docs, commit messages, or your memory; never use em dashes; secrets in a
   local environment file that is never committed; update the context file
   whenever we decide something.
3. Build one feature at a time from the files I attach: submit a part, the
   queue, operations, then the rest. After each, give me its "How to check it
   works" list and wait.
4. Write tests for every rule in each feature file's "Rules and edge cases"
   section, and set up git hooks so tests run before every commit.
5. Use made-up parts and names until I say otherwise.

Stack: [Next.js, Supabase (database and file storage), Vercel like the
original / you choose and tell me why]. Database and file access only from
server code; uploaded files are private and served through short-lived signed
links.

Start by asking your questions.
