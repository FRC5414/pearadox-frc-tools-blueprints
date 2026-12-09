# Glossary

Terms used across this repository. Give this file to your AI if it is not
familiar with FIRST robotics.

## FIRST and FRC

- **FIRST**: the nonprofit that runs youth robotics programs. Teams "compete"
  in robot games and are also judged on outreach and team culture.
- **FRC** (FIRST Robotics Competition): the high-school program. A team of
  roughly 20 to 100 students and adult mentors builds a large robot each year.
  Teams have numbers; ours is 5414.
- **FTC** (FIRST Tech Challenge) and **FLL** (FIRST LEGO League): the programs
  for younger students. FRC teams often mentor or run FTC and FLL teams as
  outreach, and train their own students on those kits.
- **Season**: the team year. Kickoff is in January, the build season follows,
  competitions run through spring, and the offseason (summer and fall) has
  training, outreach, and offseason competitions. Our tools treat "the active
  season" as a setting, and a student's membership is per season.
- **Regional or district event**: an official multi-day competition, usually
  Thursday to Saturday. **Offseason event**: an unofficial competition in the
  fall, often with two robots or a rotating drive team.
- **Pit**: the team's work area at a competition. **Pit crew** keeps the robot
  running between matches.
- **Scouting**: watching other teams' matches and recording how their robots
  perform, to plan alliances. Every student usually takes scouting shifts.
- **Drive team**: the students who operate the robot during matches, plus a
  coach. **Media**: students photographing and filming.
- **Swerve drive**: a robot drive where every wheel can steer on its own, so the
  robot can move in any direction while facing any other. Hard to drive well,
  which is why the driver trainer exists.
- **Pod**: a small build group of students with a few seats, a mentor or two,
  and a student lead, working on one piece of the robot.
- **Pearatrooping**: our team's word for helping other teams in the pits at an
  event (the team is Pearadox, so the puns write themselves). Other teams call
  this pit support or volunteering.
- **Impact Award**: FIRST's highest award, judged on a team's outreach and its
  effect on its community over years. Winning it requires documented history,
  which is why The Pearadoc exists.
- **Outreach**: events where the team demonstrates robots, runs camps, mentors
  younger teams, or represents the program in public. **TIGERs** is our team's
  own name for the outreach activities students log hours for (working a
  booth, running a camp, giving tours at an open house).
- **Pipeline**: the FLL and FTC teams and programs that feed students into the
  FRC team. "Pipeline meetings" are the trainings our students run for them.
- **Kit**: the physical robot kit for FLL or FTC; a training group works from
  one kit.
- **The Blue Alliance (TBA)**: a free public database of FRC events, teams, and
  match results with an API our tools use to autofill event details.
- **Onshape**: the cloud CAD program the team designs in. **DXF**: a flat
  drawing file a router or laser cutter reads. **CAM**: preparing the cut path
  from a drawing. **Powder coat**: a painted finish applied after machining.

## Roles on the team (as our tools use them)

- **Student**: a team member in high school. Membership is per season and
  requires completing a list of requirements by their deadlines.
- **Parent** (or guardian): has their own account, linked to one or more
  students after a mentor approves the link. Handles travel forms and
  payments.
- **Mentor**: an adult volunteer. Mentors get granular permissions, not just a
  role, so one mentor can verify fees and another can review applications.
- **Admin**: a mentor with every permission.
- **Committee member**: a parent or supporter who helps run the team without
  mentoring; gets specific permissions only.
- **Alumni**: former students; kept for contact and history.
- **Teacher**: a school staff member with their own account who chaperones
  and covers meetings. Not "staff" in our sense: a teacher can look but not
  change anything in the sibling tools.
- **Staff**: shorthand for mentors, admins, and committee members together.
  Teachers are not included.
- **Standing**: whether a student is a member in good standing for the active
  season. Missing a requirement deadline puts a student on hold, and every tool
  reads standing before letting a student in.

## Software terms

- **Web app**: a website that does things, as opposed to one you only read.
- **Database**: where the app stores its records. **Postgres** is the
  database we use; **Supabase** hosts it for us.
- **Table**: one kind of record in a database (students, parts, events).
- **API**: a way for one program to talk to another. Our apps talk to the
  database through Supabase's API and to Google Drive, Slack, Onshape, and The
  Blue Alliance through theirs.
- **Deploy**: put a new version of an app on the internet. Ours deploy on every
  push to the main branch of the code repository.
- **Repository (repo)**: a project's code and history, kept in git and on
  GitHub.
- **Single sign-on (SSO)**: signing in once and being recognized by several
  apps.
- **Guest link**: a long secret web address that lets someone with no account
  do one small job, such as sending photos for review.
- **Cookie**: a small token the browser holds after sign-in so the site knows
  who you are on the next page.
- **Permission**: a label on an account that unlocks a specific capability.
- **Rate limit**: a cap on how many requests one visitor can make per minute,
  so a public page cannot be hammered.
- **Cron job**: a task that runs on a schedule with nobody clicking anything.
- **Service account**: a robot account an app uses to talk to Google Drive
  without a person signing in.
- **Shared drive**: a Google Drive folder owned by the organization rather
  than a person, so it survives people leaving.
- **PWA** (progressive web app): a web page a phone can "install" on its home
  screen and open with no signal.
- **Context file**: the file an AI coding tool reads at the start of every
  session (Claude Code calls it `CLAUDE.md`). Everything you want it to always
  know goes there.
- **Migration**: a scripted change to the database's structure, run once.
- **Test**: code that checks other code. **Git hook**: a script that runs tests
  automatically before a commit or push is allowed.
