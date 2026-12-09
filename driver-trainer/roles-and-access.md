# Driver Trainer: roles and access

The trainer has almost no roles of its own. Every drill works for anyone, with
no account. Roles only matter for the optional saved runs, where the team's
wider account system (see `shared/accounts-and-single-sign-on.md`) decides
who may save and who may read the boards.

## Who can do what

| Capability | Anyone, signed out | Student | Staff (mentor or admin) | Parent or teacher |
|---|---|---|---|---|
| Drive every drill, use ghost, custom layouts, run log, offline file | yes | yes | yes | yes |
| Sign in from the trainer | yes | yes | yes | yes, but no saving |
| Save timed runs | no | yes, if it turns saving on | yes | no |
| See their own top three runs | no | yes | yes | no |
| See everyone's runs on a ranked board | no | no | yes, with the roster permission | no |
| Be locked out of later drills by the ladder | no | yes | no | no |
| See the developer mode's tuning controls | yes, by address | yes | yes | yes |

## The rules behind the table

- **Practice needs no account.** The trainer is a public static page. An
  account only buys saving and ranking. This keeps it usable at home and in a
  venue with no network.
- **Saving is a choice, made each browser.** A leftover sign-in never starts
  saving by itself. A driver must press the button, and a label stays on the
  field while it is on.
- **Only students are ladder-locked.** The ladder is a teaching nudge for new
  students. Staff, signed-out visitors, and the offline file see everything.
- **Mentors see rankings; students do not see ranks.** A student sees only
  their own top three. A rank can discourage a beginner; a mentor needs it to
  find who is practicing.
- **Parents are not part of this tool.** They are not admitted to saving or
  the boards. Teachers can read no one else's runs.
- **A mentor "viewing as" a student cannot write.** The viewing mode is
  read-only, so nothing a mentor does while looking at a student's page ever
  creates or changes a run for that student.
- **Turned-off and unverified accounts cannot save,** the same standing rule
  every team tool follows.
- **The developer mode is not a permission.** It is a hidden address
  option that shows tuning controls. Runs made with it are never saved, so it
  cannot be used to post a better score.

## Related

- [features/saved-runs-and-score-boards.md](features/saved-runs-and-score-boards.md)
- [features/build-up-ladder.md](features/build-up-ladder.md)
- `../shared/accounts-and-single-sign-on.md`
