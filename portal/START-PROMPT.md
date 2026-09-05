# Starter prompt: The Portal

Copy everything below the line into your AI coding tool as your first message,
in a new empty folder. Attach the files it names. Edit the parts in square
brackets first.

---

I want to build a team membership portal for my FIRST Robotics Competition
team. It is the account system for students, parents, and mentors, and it
tracks the requirements each student must complete each season to be a member.
I am [not a programmer / a beginner / an experienced developer], so explain
choices in plain language and give me a recommendation whenever you ask me
something.

I am attaching:

- `README.md`: the concept of the portal we are copying. Read it first.
- `roles-and-access.md` and `data-model.md`: the roles, permissions, and
  records, in plain language.
- `shared/quality-bar.md`: the standard I want you to hold yourself to on
  every feature.
- [`shared/hosting-and-costs.md`: I want to use the same free services the
  original uses.]
- [`shared/accounts-and-single-sign-on.md`: I plan to add more tools later
  that share this portal's sign-in, so design the account system for that.]

About my team: [team number and name], about [N] students and [N] mentors. We
[already have / do not yet have] a team domain name. Our time zone is [zone].

What I want from the README's areas: [keep all / list the areas to keep].
Things my team does differently: [list, or "nothing yet"].

How I want to work:

1. Before writing any code, ask me every question you need answered, in one
   batch, recommendation first. Include the questions about accounts, the
   season, and hosting.
2. Then write a short plan, area by area, and a context file (`CLAUDE.md` or
   your tool's equivalent) that records our decisions and these standing
   rules: never deploy or push to the live site without asking me; never put
   student or parent personal information in docs, commit messages, or your
   memory; never use em dashes; secrets go in a local environment file that
   is never committed; update the context file whenever we decide something.
3. Build the accounts area first, one feature at a time. I will attach one
   feature file per step. When a feature is done, give me its "How to check it
   works" list and wait for me to try it.
4. Write tests for every rule in each feature file's "Rules and edge cases"
   section, and set up git hooks so tests run before every commit.
5. Use made-up data until I say otherwise. Never ask me for real student
   information.

Stack: [use Next.js, a hosted Postgres database from Supabase, and Vercel like
the original / you choose and tell me why]. The database is accessed only from
server code, with the privileged key in an environment variable, and every
route checks sign-in and permission first. Timestamps are stored as Unix
seconds; day calculations use my time zone.

Start by asking your questions.
