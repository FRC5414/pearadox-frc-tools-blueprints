# Attendance Kiosk: limitations and backlog

Honest gaps in what exists today, and features that were planned but not
built. Nothing security-related is listed here on purpose; this is about
functionality and operational limits.

## No offline mode yet

If the internet connection goes down, or a school or venue's network
filtering blocks the kiosk's traffic, nobody can sign in or out at all,
and there is no local record kept during the outage. The long-term wish is
for the kiosk to queue scans locally while offline and sync them once the
connection returns, with an unmistakable on-screen banner while offline so
staff know to bring up a phone hotspot or otherwise reconnect before the
meeting ends. A fuller version of this idea would let the kiosk work
entirely from a locally cached copy of the roster, not just queue scans.
Neither piece is built yet.

## No historical import

Attendance history from years before this system existed (spreadsheets,
an older local database) has not been brought into this system. Reports
and hours totals only reflect data recorded since this tool went live.

## Large one-off events could run into a shared platform limit

Most cloud databases (this one included) return at most a fixed number of
rows per request. Ordinary meeting attendance is nowhere close to that
limit, but a single very large, all-day public event with an unusually
large crowd could theoretically approach it on the couple of screens that
read a full day's records without paging through them in batches. This
has not actually happened at normal team size; it is worth a note for
anyone scaling this up to a much bigger crowd.

## No admin-visible trail for blocked sign-in attempts

An unrecognized number is refused at sign-in (see
[features/scan-in-and-out.md](features/scan-in-and-out.md)) and nothing is
recorded about the attempt. A brand-new member who tries to sign in before
an admin has added them leaves no trace anywhere; they simply have to go
find a mentor. A wanted improvement is to log rejected attempts somewhere
an admin can see, without creating a placeholder person for every failed
guess.

## No way to merge a person's history after their ID number changes

If a member's badge or ID number ever legitimately changes (a corrected
student ID, for example), their past visits stay attached to the old
number, and their new number starts a fresh, empty-looking history. Today
an admin has to notice and manually account for this; a proper "merge
these two into one person's full history" tool is wanted but not built.

## No lightweight headcount-only view

A staff member's phone, once paired, is a full kiosk: the entire scan
screen and all its actions, not just a simple list. A lighter view meant
just for a quick headcount (during a fire drill, for example) was
considered and would be safer to leave open casually on a personal phone,
but it has not been built; the wall's search feature (see
[features/roster-wall.md](features/roster-wall.md)) already covers a
decent chunk of that need by letting someone search for a specific
person's name on an already-paired device.

## Ending a special event does not sign everyone out of it

Ending an event (see [features/event-attendance.md](features/event-attendance.md))
only clears the on-screen label everywhere; it does not also close out
everyone still signed in under it. Staff currently run the ordinary
end-of-meeting bulk sign-out separately afterward. A single combined
action would be a nice convenience.

## Visits closed with "no credit" are hard to find later

A visit a staff member deliberately closes with no credit (see
[features/staff-tools-on-the-wall.md](features/staff-tools-on-the-wall.md))
is easy to spot on the kiosk's own daily list, but there is not yet a
dedicated screen for reviewing them from the team's membership system.

## A leaderboard tab was planned but never built

The wall's day-view screen reserves a spot for a "who has attended the
most sessions" leaderboard, ranked without showing hours or exact numbers
(first names only), matching a feature the previous system had. It has
never actually been built.

## No sound or vibration on a scan

Feedback is entirely visual (the banner and the wall). A team running a
loud shop space might want an audible confirmation as well; this was
considered and dropped, not built.

## Fixed visual theme

The screen uses one fixed, dark color scheme matching the team's branding.
There is no light-mode option or user-adjustable theme.

## Sign-up chips appear only on the mentoring device

The ordinary sign-in kiosk mirrors who is mentoring but not who is expected.
Showing students there that they are on today's sign-up list would be a small
addition, since the data is already on each person's record.

## Mentoring toggles cannot be changed from other devices

The mirror is read only. A student who sees they are not clocked in must go
to the mentoring device or a mentor; a normal kiosk tap never touches
mentoring.

## The mentoring device's wall lags other sign-ins during a batch

While a mentor is marking several people, the wall deliberately does not
refresh for about half a minute after the last tap, so a new arrival at the
main kiosk appears only after that pause.
