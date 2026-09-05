# Shared computers: machines with nobody signed in

Three of our tools run on machines that belong to the team, not to a person:
the kiosk tablet at the shop door, the shop computer next to the router, the
team laptops in the design lab, and the media lab computer students upload
from. Nobody should have to sign in to a shared machine with a personal
account (they forget to sign out, and the next student inherits their access),
and nobody should have to sign in at all to sign in for attendance. This is
the pattern all three tools share.

## The idea

A mentor sets up the machine **once**, from the tool's roster or admin page,
giving it a label ("Router PC", "Design lab 3", "Front door tablet"). The
machine gets its own long-lived session that is **not a person**: it can do
exactly one job and nothing else, and a mentor can end it from the same page
at any time.

## The rules every implementation follows

1. **The machine's session is separate from personal sign-in.** It uses its
   own signing secret and a cookie that never travels to the other tools, so a
   stolen device cookie is worthless anywhere but that one app.
2. **The session is a database record, checked on every request.** The cookie
   only proves the record exists. The record is the thing a mentor can kill,
   and killing it takes effect on the machine's next click. If the check
   cannot read the database, it fails closed: the machine is treated as not
   set up.
3. **The machine is not a person and carries no personal permissions.** What
   it can do is a fixed short list written into the app, not a grant somebody
   gave a human.
4. **When both a personal sign-in and a machine session are present, the
   machine wins.** Otherwise a left-behind personal login silently takes over
   the machine.
5. **Attribution is not authentication.** A shared machine can record *who*
   did something (a required "who is this?" picker before submitting a part or
   uploading a photo) and the app says plainly that the name is a claim, not a
   verified identity. Anything that must be trusted (approving, deleting,
   granting) needs a real person signed in, or a brief staff unlock that
   re-locks on its own.
6. **There is a page a mentor can actually use to see every machine and end
   its session**, with the label, when it was set up, and when it was last
   seen. "Edit the database" is not a page.
7. **The session has a stated length and a reason** (a build season plus some
   slack, for example), because the length encodes how often the machines get
   reimaged and how bad a forgotten session would be.
8. **Each tool writes down what its machines may NOT do, and why refusing is
   safer.** The shop computer moves parts through the queue but cannot submit
   or delete one. The team laptop submits parts with a required submitter but
   cannot touch the queue. The upload station uploads with a required "who is
   this from" but cannot review or publish. The kiosk signs people in and out
   and nothing else without a staff unlock.

## Where it applies and where it does not

Use it for a machine the team owns, in a room the team controls, doing a
repetitive job. Do not use it for anything a student would do from home (that
is what personal sign-in is for), and do not let it become a way around the
roster: a machine is a capability, not a member.

## What to tell your AI

- "Add a shared-machine session for [the shop computer]. A mentor sets it up
  from the roster page with a label and can end it there. Its own secret, its
  own host-only cookie, a database row checked on every request, fail closed.
  The machine is not a person: it can only [list], and it records who claims
  to have done each action without treating that as verified."
