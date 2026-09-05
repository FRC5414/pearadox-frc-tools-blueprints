# Starter prompt: Media Library

Copy everything below the line into your AI coding tool as your first message,
in a new empty folder. Attach the files it names. Edit the parts in square
brackets first.

---

I want to build a photo and video library for my FIRST Robotics Competition
team: the files stay in Google Drive, the app keeps a searchable index with
tags for season, event, and subject, contributors upload after events, a
reviewer approves and publishes the best to a public gallery. I am [not a
programmer / a beginner / an experienced developer], so explain choices in
plain language and give me a recommendation whenever you ask me something.

I am attaching:

- `README.md`: the concept of the library we are copying. Read it first.
- `roles-and-access.md` and `data-model.md`.
- `shared/quality-bar.md`: the standard to hold yourself to.
- [`shared/hosting-and-costs.md`: same free services as the original.]
- [`shared/shared-computers-pattern.md`: our media lab computer will upload
  with nobody signed in.]

About my team: [team number and name]. We [have / are applying for] Google
Workspace for Nonprofits. Our existing photos are in [a shared drive / a paid
photo site / phones]. Roughly [N] GB.

This tool will be [standalone with its own sign-in / one of several tools
sharing our portal's sign-in; see `shared/accounts-and-single-sign-on.md`].

What I want from the README's features: [keep all / list]. Things we do
differently: [list, or "nothing yet"].

How I want to work:

1. Before writing any code, ask me every question you need answered, in one
   batch, recommendation first. Include the Google Drive setup (service
   account, archive drive, public drive) and our tag kinds.
2. Then write a short plan and a context file (`CLAUDE.md` or your tool's
   equivalent) with our decisions and these rules: never deploy or push to the
   live site without asking me; never put personal information in docs, commit
   messages, or your memory; never use em dashes; secrets and service account
   keys in a local environment file that is never committed; update the
   context file whenever we decide something; no person tags and no facial
   recognition, ever.
3. Build one feature at a time from the files I attach: indexing, the
   library, uploads, review, publishing. After each, give me its "How to check
   it works" list and wait.
4. Write tests for every rule in each feature file's "Rules and edge cases"
   section (tag derivation and season rules especially), and set up git hooks
   so tests run before every commit.
5. Use a test drive with made-up photos until I say otherwise.

Stack: [Next.js, Supabase for the index, Vercel, Google Drive API like the
original / you choose and tell me why]. Database and Drive access only from
server code. The archive drive is never shared broadly; publishing copies to a
separate public drive.

Start by asking your questions.
