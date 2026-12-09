# The defense drill

**Who uses it:** drivers, coaches
**Part of:** Driver Trainer
**Builds on:** [curriculum-drills.md](curriculum-drills.md), [ghost-and-goals.md](ghost-and-goals.md)

## Why it exists

Getting past a defender with a change of direction, instead of a shove, is a
skill that is hard to practice: you need a second robot and a second driver who
will defend the same way twice. The trainer provides a computer defender (and a
computer attacker) that reacts to what it saw a moment ago, the way a person
does.

## What it does

- Puts a second, solid robot in red between the driver and a target, and the
  job is to reach the target or get past a field line without a push. The drill
  runs across the field on the middle line of the chosen placement.
- Offers **reach the point** and, on the season field, **get past the line**.
- Has three opponent levels. Easy reacts slowly and at half speed and always
  chases a fake. Medium and Hard drive at the driver's speed, react faster, and
  sometimes stay home instead of biting on a fake.
- Lets the driver **play defense** instead: the computer attacker starts where
  the driver would and tries a straight run, a juke, a spin or a back-out, and
  the driver must stop it.
- Counts attempts, clean attempts (no contact), attempt times, the crossing
  used, seconds of contact, seconds of pushing, pin fouls, and, when defending,
  stops and the delay each attempt cost the attacker.
- Ends the attempt when the target is reached or time runs out (a fixed length
  per attempt when defending), then asks the driver to return to the start
  square for the next one.
- Shows a demonstration of the attacker's moves with the ghost, and a Goal row
  of a time per attempt.
- Can **record** a drill's sticks to a file and replay it exactly, for
  studying one attempt.

## How it flows

1. The driver picks Defense, a role, a variant, and an opponent.
2. The defender waits in front of the target; the driver starts in a corner.
3. The driver tries a move; the defender answers after its reaction delay.
4. The attempt ends, the counts update, and the driver returns to the start.
5. After several attempts the results show how often they got through cleanly.

## Rules and edge cases

- **The computer drives through the same sticks, pipeline and robot model.**
  It gets no free speed or grip. Its speed and turning follow the driver's
  speed percentages, so practice at half speed gives a slower defender.
- **It reacts late, on purpose.** It sees the world a short reaction delay in
  the past, so a quick cut can fool it. The skill is seeing whether it
  followed you before you cut.
- **It does not answer the same way twice.** It randomly chooses to bite or
  stay home for a few seconds at a time, so memorizing one move does not work.
- **Pins are a foul, counted, not hidden.** A pin that was not created by
  the defender's own choice is not held against it; a "no giveaway" rule keeps
  the computer from pinning itself.
- The defender may be kept within the zone the drill was set in, or allowed to
  chase anywhere within its leash, by an option the run log records.
- The recorded file holds sticks only; nothing personal is in it.

## What it needs to remember

Per attempt: start, end, contact seconds, push seconds, pin fouls, which
crossing was used, and for the defense role the attacker's delay.

## What the screen looks like

```
+--------------------------------+
| Defense   You play: [offense]  |
| Variant [get past line]        |
| Opponent [Medium]  Chase [ ]   |
| Attempt 3 of 5                 |
| Clean 2   Contact 1.4 s        |
| Goal: through in 4.4 s or less |
+--------------------------------+
```

## How to check it works

- [ ] Easy always chases a fake; Hard sometimes does not.
- [ ] A clean pass shows zero contact seconds.
- [ ] Switching to defense role makes the computer attack.
- [ ] A recorded attempt replays to the same result.
- [ ] Lowering max speed slows the defender too.

## Related

- [cycles-and-shooting.md](cycles-and-shooting.md)
- [match-drill.md](match-drill.md)
