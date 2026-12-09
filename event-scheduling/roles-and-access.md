# Competition Scheduler: roles and access

## Who can do what

| Capability | Anyone with a link, no sign-in | Any signed-in team member (not a parent) | Person on the event's own roster | Schedule lead | Mentor / admin |
|---|---|---|---|---|---|
| View the wall-style venue-screen link for a published event | Yes | Yes | Yes | Yes | Yes |
| View a published event's own page and full schedule | No | Yes | Yes | Yes | Yes |
| See "my schedule" (their own shifts) | No | Only if not on the roster | Yes | Yes | Yes |
| View a draft event at all | No | No | No | Yes | Yes |
| Enter their own availability while a draft | No | No | Yes, while a draft | Yes | Yes |
| Enter anyone's availability | No | No | No | Yes | Yes |
| Edit a draft's days, jobs, roster, and role preferences | No | No | No | Yes | Yes |
| Run the schedule generator / edit the grid by hand | No | No | No | Yes | Yes |
| Publish or unpublish an event | No | No | No | No | Yes |
| Copy an event | No | No | No | No | Yes |
| Download the spreadsheet export | No | No | No | Yes | Yes |
| Create or regenerate the venue-screen link | No | No | No | Yes | Yes |
| Grant or revoke schedule-lead standing | No | No | No | No | Yes |

## The rules behind it

- **Parents have no access of any kind.** They are turned away from every
  page in this tool, including the students' own event pages. A student who
  wants to share their schedule with a parent does it themselves, for
  example with a screenshot.
- **Teachers can look but not change anything.** A teacher signed in through
  the team portal sees what a plain student sees (published schedules and
  their own page) and every attempt to save a change is refused, except
  signing out. They never count as staff or schedule leads, and they are
  not offered in the lists leads pick people from.
- **Access is an explicit list of roles, not "everyone except parents".**
  Students, teachers, and staff are let in. Parents and any role the portal
  invents later are turned away until someone adds them on purpose, so a new
  kind of account fails closed instead of quietly gaining access.
- **A student in poor standing with the team loses access automatically.**
  If a student has missed a team-wide requirement (a deadline, a
  membership check the whole team enforces), every one of this tool's pages
  treats them as if they were signed out, the same as every other team
  tool. Nothing in this tool needs to know why; it just defers to the
  team-wide standing check.
- **Schedule lead is a role granted inside this tool, not a team-wide
  staff permission.** A mentor grants it to individual students from a
  dedicated page (see
  [features/grant-schedule-leads.md](features/grant-schedule-leads.md)). It
  gives a student everything a mentor can do to build and edit a draft
  schedule, but never publishing, never granting the same standing to
  someone else, and nothing outside this tool.
- **Drafts are invisible to ordinary members.** Only schedule leads and
  mentors can even see that a draft event exists; everyone else's event
  list only shows events that have been published.
- **Being on an event's roster is what unlocks self-service availability
  and "my schedule".** Someone not added to a specific event's roster can
  still see that event's full published schedule (if they are signed in and
  not a parent), but has no shifts of their own to enter or view for it.
- **The venue-screen link is the one deliberate exception to "sign in
  first."** It exists specifically for a shared machine nobody personally
  owns, and it only ever shows the same information every signed-in member
  already sees; it grants no other capability and reaches no other page.

## Related

- [features/grant-schedule-leads.md](features/grant-schedule-leads.md)
- [features/publish-a-schedule.md](features/publish-a-schedule.md)
- [features/show-the-schedule-on-a-venue-screen.md](features/show-the-schedule-on-a-venue-screen.md)
- [how-we-built-it.md](how-we-built-it.md)
