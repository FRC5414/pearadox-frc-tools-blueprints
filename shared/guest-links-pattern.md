# Guest links: letting people in who have no account

Two of our tools let someone with no account do one small job: an outside team
we help asks the parts tracker to machine a part, and a parent or a family
friend drops photos from a competition into the media library. Both use the
same pattern, a **secret link**, and it is the sibling of
[shared-computers-pattern.md](shared-computers-pattern.md): that one is for a
machine with nobody signed in, this one is for a person who will never have
an account.

## The idea

A mentor makes a link for one purpose ("photos from the fall offseason event",
"parts for a team we mentor") and hands it out. Opening the link shows a small
page that can do that one job and nothing else. There is no sign-up, no
password, and nothing saved in the guest's browser.

## The rules every implementation follows

1. **The link is the whole credential.** Anyone holding it can use it, so it
   is long and random, and the database stores only a scrambled fingerprint of
   it (a hash), never the link itself. Someone who reads the database still
   cannot use any link. If you want staff to be able to show a link again
   later, rebuild it from the row and a server secret rather than storing it.
2. **A guest is not a signed-in user.** The code that answers "who is this
   person?" for members never sees a guest. Guest pages live under their own
   address prefix, and the sign-in gate lets that prefix through and nothing
   else, so an ordinary page can never be reached by accident with a link.
3. **Everything a guest sends waits for a person.** A guest's part request or
   photo lands as "waiting for review" and stays out of every normal list,
   count, and public page until a mentor accepts it. That review is the real
   security boundary; the link only decides who may knock.
4. **A guest sees only their own things.** Their own past requests and their
   state, never anyone else's, never a member's name, never the internal
   steps.
5. **Every link has limits and an off switch.** An expiry, a cap on how much
   it can upload or how many open requests it can have, rate limits on every
   guest address, a pause button for when the shop is too busy, and one-click
   revoke. The cap is counted when an upload starts and never given back, so
   a link cannot be drained by starting and cancelling.
6. **The guest page is handed the minimum.** The link's title and what it is
   for, nothing about the team's members or settings.
7. **Names typed by a guest are claims.** "From: Ada's mom" is shown to the
   reviewer as typed, never treated as an identity, and never matched to an
   account.

## Where it applies and where it does not

Use it for a narrow, reviewable job done by people you will never give an
account: a request, an upload, a form. Do not use it for anything that changes
team data directly or shows anything private, and do not let a guest link
become a back door into the member side of a tool.

## What to tell your AI

- "Add guest links to [tool]. A staff member creates a link for one purpose,
  with an expiry and limits. Store only a hash of the token. Guest pages and
  guest API calls live under their own prefix that the sign-in gate lets
  through; the normal 'who is signed in' code never sees a guest. Everything a
  guest submits is pending until staff review it, and a guest can see only
  their own submissions. Rate limit every guest route."
