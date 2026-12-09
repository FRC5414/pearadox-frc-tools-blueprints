# Starter prompt: Driver Trainer

Copy everything below the line into your AI coding tool as your first message,
in a new empty folder. Attach the files it names. Edit the parts in square
brackets first.

---

I want to build a browser driving simulator for my FIRST Robotics Competition
team's driver training: a swerve robot on a field, driven with a game
controller through the same stick handling as our competition robot, with
practice drills (shuttle runs, circles, figure 8s, S-curves) counted
automatically. I am [not a programmer / a beginner / an experienced
developer], so explain choices in plain language and give me a recommendation
whenever you ask me something.

I am attaching:

- `README.md`: the concept of the trainer we are copying. Read it first.
- `roles-and-access.md` and `data-model.md`.
- `shared/quality-bar.md`: the standard to hold yourself to.
- [`shared/hosting-and-costs.md`: a static site on free hosting.]
- [`shared/accounts-and-single-sign-on.md`: only if we want optional saved runs
  through our portal sign-in.]

About my team: [team number and name]. Our drive code is [language and how
it turns stick values into a robot command; paste the relevant code or
describe the steps: deadband, squaring, acceleration limit, cutoff]. Our robot's
top speed and acceleration are [numbers]. The game this season is [name].
We have [do / do not] recorded logs from the real robot to check against.
Our curriculum drills are [list, or "suggest some"].

This tool will be [standalone with no accounts / one of several tools sharing
our portal's sign-in].

What I want from the README's features: [keep all / list]. Things we do
differently: [list, or "nothing yet"].

How I want to work:

1. Before writing any code, ask me every question you need answered, in one
   batch, recommendation first. Include how our robot code handles the sticks,
   what field this season has, and whether we want saved runs.
2. Then write a short plan and a context file (`CLAUDE.md` or your tool's
   equivalent) with our decisions and these rules: never deploy or push to the
   live site without asking me; never put student personal information in docs,
   commit messages, or your memory; never use em dashes; keep the simulation
   code free of anything that touches the screen; units are metric inside and
   feet outside; update the context file whenever we decide something.
3. Build in this order and give me each feature's "How to check it works" list
   before moving on: the drive steps copied from our robot code, a simple robot
   model, one field and one drill, the other drills, timed runs and the run
   log, then the rest.
4. Write tests for every rule in each feature file's "Rules and edge cases"
   section, and set up git hooks so tests run before every commit. Replay real
   robot logs through the stick steps if I have them.
5. Use made-up drivers and names until I say otherwise.

Stack: [a static site built with Vite and TypeScript, three.js for the 3D view
like the original / you choose and tell me why]. No server of its own; saved
runs, if wanted, go to our portal and are scored there.

Start by asking your questions.
