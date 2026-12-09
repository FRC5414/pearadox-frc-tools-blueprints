# Pods: build timeline, as-built record and blocked days

**Who uses it:** students (read), pod leads (record), mentors and admins (plan and read the report)
**Part of:** Team Portal
**Builds on:** pods-sign-up-and-board.md, season-meeting-calendar.md

## Why it exists

Mentors wanted a simple chart of when each robot group would do design, fabrication, programming and assembly, and later wanted to compare the plan with what really happened. Without a record, every season's schedule is a guess, and nobody can say why a build slipped. This feature adds a chart under the pods board with a planned layer set by staff and an as-built layer recorded by the people doing the work.

## What it does

- Each robot pod is one build with rows (phases). "Add starter phases" fills an empty pod with design, fabrication, programming, electrical, assembly and testing laid out from the build start date. Rows can also be added by name, or copied from another pod.
- Weeks run across the chart. Lines mark the build start and today, a pink band marks each competition, and shaded ranges mark spans such as a break with no meetings (hatched gray) or a long all-day meeting (green). Each toggles on or off per viewer.
- Dragging a bar moves its dates, dragging an end changes its length, and dragging up or down moves it to another row in the same pod.
- A **robot block** sits above the pods: each robot (a competition robot, a starter robot) is built from a list of pods and waits on their assembly rows.
- A row can **wait on** other rows. This is a warning only: nothing moves by itself.
- A row can be a **milestone** (a single day, such as a first drive), drawn as a diamond.
- **As built:** a row records an actual start and finish. The planned bar turns pale with an outline and a solid thinner bar is drawn over it. A row counts as done when it has an actual finish.
- **Blocked days:** a row can record date ranges when work was blocked, each with a reason (robot in use, waiting on parts, waiting on another pod, waiting on design, not enough people, other), an optional row that caused it, and a short note.
- Each row has an optional "done when" line, so the programming starter row can say it is done when the code is good enough to practice with.
- Staff see a planned versus as-built report per role: median planned, actual and blocked days, median finish slip and the most common block reasons.

## How it flows

1. A mentor or admin lays out each pod's plan. The plan is the baseline and only staff change it, so the baseline cannot drift to match reality.
2. Students open the pods page and see every pod's and robot's timeline read-only, with a "just my pod" switch on by default. Names appear only for their own pod.
3. When work really starts or ends, the pod's student lead (or a staff member who may edit that pod) records the actual dates and any blocked days from the row's dialog, using a Today button on a phone.
4. The chart shows rows behind schedule (red outline) or late to start (amber outline). Staff read the report to plan the next season.

## Rules and edge cases

- **Plan versus actual are separate fields.** A lead can never change a planned date, add a row or delete one. Only recorded facts.
- **A lead's right follows the lead job.** Lose the lead job and the right to record is gone on the next request.
- **Blocked ranges must sit inside the as-built span.** Moving the actual dates so a range would fall outside is refused with the range named, never silently deleted.
- **Counts are given in days and in meeting days**, since the team only works at meetings; cancelled and information-only calendar days do not count.
- **The report counts only really recorded rows**, not rows ticked done before as-built existed.
- **Hidden toggles never resize the chart:** hidden ranges still count toward its span.
- Every as-built or blocked-days change appears in the admin change feed, with the student lead's full name for the admin.
- Fail soft: before the database additions exist, the chart falls back to the simpler version and writes answer that a database update is needed.

## What it needs to remember

For each row: a name, optional role, planned start and end, optional actual start and finish, an optional done-when line, whether it is a milestone, and which rows it waits on. For each blocked range: dates, a reason, an optional causing row and a note. For each robot: a name and its pods. For each season: shaded date ranges with a kind and a label.

## What the screen looks like

```
+--------------------------------------------------------------+
| Build timeline   Show: [Competitions] [Break] [Long meeting]  |
+--------------------------------------------------------------+
| Dates            | Jan 05 | Jan 12 | Jan 19 | Jan 26 | Feb 02 |
| Robot A          | ======== waits on Assembly rows ========   |
| Pod A  Design    | [pale plan ======]                         |
|        as built  |    [solid ===XXX===>]  X = blocked days    |
|        Fabrication                  [====]   <>  first drive  |
+--------------------------------------------------------------+
```

## How to check it works

- [ ] Add starter phases to an empty pod and drag one bar; its dates change and nothing else moves.
- [ ] As a pod lead, record an actual start and one blocked range, and confirm the plan is untouched.
- [ ] Record a blocked range, then try to move the actual dates away from it and confirm the refusal names the range.
- [ ] As a student, confirm every pod's timeline is visible but only your own pod shows names.
- [ ] Negative check: a lead of one pod cannot edit another pod's dates.

## Related

- pods-sign-up-and-board.md
- season-meeting-calendar.md: where competition dates and meeting days come from.
