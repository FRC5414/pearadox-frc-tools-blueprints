# Starter prompt: Attendance Kiosk

Copy everything below the line into your AI coding tool as your first message,
in a new empty folder. Attach the files it names. Edit the parts in square
brackets first.

---

I want to build an attendance kiosk for my FIRST Robotics Competition team: a
web page that runs on a tablet at our shop door, shows everyone on the roster,
and lets students tap to sign in and out. Records go straight to a cloud
database so our other tools can read them. I am [not a programmer / a beginner
/ an experienced developer], so explain choices in plain language and give me
a recommendation whenever you ask me something.

I am attaching:

- `README.md`: the concept of the kiosk we are copying. Read it first.
- `roles-and-access.md` and `data-model.md`.
- `shared/quality-bar.md`: the standard to hold yourself to.
- `shared/shared-computers-pattern.md`: the kiosk is a paired device, not a
  signed-in person; follow this pattern.
- [`shared/hosting-and-costs.md`: same free services as the original, and the
  kiosk is on all day, so follow its compute-budget rules.]

About my team: [team number and name], about [N] students. Our time zone is
[zone]. The roster comes from [our portal's shared database / a spreadsheet I
will give you, with made-up names for now].

What I want from the README's features: [keep all / list]. Things we do
differently: [list, or "nothing yet"].

How I want to work:

1. Before writing any code, ask me every question you need answered, in one
   batch, recommendation first. Include how devices get paired and revoked,
   and where the roster comes from.
2. Then write a short plan and a context file (`CLAUDE.md` or your tool's
   equivalent) with our decisions and these rules: never deploy or push to the
   live site without asking me; never put student personal information in
   docs, commit messages, or your memory; never use em dashes; secrets in a
   local environment file that is never committed; update the context file
   whenever we decide something.
3. Build one feature at a time from the files I attach, the wall first. After
   each, give me its "How to check it works" list and wait.
4. Write tests for every rule in each feature file's "Rules and edge cases"
   section, especially time-zone and duplicate-record rules, and set up git
   hooks so tests run before every commit.
5. Use made-up names and photos until I say otherwise.

Stack: [Next.js, Supabase, Vercel like the original / you choose and tell me
why]. Database access only from server code. Timestamps as Unix seconds; day
bucketing in my time zone. The wall must refresh no faster than every 30
seconds, pause when the tab is hidden, and fetch everything in one request.

Start by asking your questions.
