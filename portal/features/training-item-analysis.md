# Item analysis: finding bad questions

**Who uses it:** mentors with training-management access
**Part of:** Team Portal
**Builds on:** training-self-assessments.md

## Why it exists

When a lot of students get the same self-assessment question wrong, the natural assumption
is that the material is hard. Sometimes it is; sometimes the QUESTION is the problem, a
misleading wording, an answer key that is actually wrong, or a source document that changed
after the question was written. This report is aimed squarely at the second case: it finds
questions worth a mentor's second look, not students who need extra help.

## What it does

- For each question in an assessment, it looks at every student's full sequence of attempts,
  not just their first try, and flags patterns that point at the question itself rather than
  at how hard the material is.
- One flag catches a question where most of the people who miss it pick the exact same wrong
  answer, which usually means a wrong key or a trap answer that looks right.
- A second flag catches a student who is told they got a question wrong, comes back later,
  and gives the identical wrong answer again, which suggests either the key is wrong or a
  source they are relying on genuinely disagrees with it.
- A third flag catches a student who keeps changing their answer across retakes without ever
  landing on it, which suggests the wording or the choices are confusing rather than the
  student not knowing the material.
- A fourth flag compares the students who otherwise score highest against those who score
  lowest; if the top scorers get a specific question wrong MORE often than the bottom
  scorers, that is strong evidence the answer key itself is wrong.
- Questions are ranked against other questions of the same answer TYPE, not against every
  question on the team, since a much harder answer format (like ranking a long list) is
  naturally missed more often without that being a defect.
- A flag is a prompt to look at the question, never an automatic verdict; the report always
  shows the actual numbers behind a flag so a mentor can judge it for themselves.
- The report never shows or exports any individual student's name or identity; every number
  it shows is a total or an average across a group.

## How it flows

1. A mentor with access to the report opens it for one assessment.
2. The report looks at every student's full history of attempts on each question, not just their first try, and ranks questions by how strong the warning signs are, not by raw miss rate.
3. It compares each question only against others of the same answer format, so a naturally harder question type is not unfairly flagged just for being harder.
4. A flagged question shows one of four warning signs: most people who miss it pick the same wrong answer, a person is told they are wrong and comes back later with the identical wrong answer, a person keeps changing their answer without ever landing on it, or the students who otherwise score highest miss it more often than the students who score lowest.
5. The mentor opens a flagged question to see the actual numbers behind the flag, and decides for themselves whether the question, its wording, or its answer key needs a second look.
6. If a question does not have enough attempts on record yet, it shows no flags at all, rather than a flag based on too little to mean anything.
7. From there, the mentor can go fix the question directly in the assessment, and future attempts are judged against whatever they change.

## Rules and edge cases

- **The unit being analyzed is one person's full history on one question, not a single
  attempt.** Counting every attempt separately lets one person who retried dozens of times
  drown out everyone else; only counting a person's first try throws away exactly the retake
  pattern the "keeps giving the same wrong answer" and "keeps changing answers" flags depend
  on. Grouping by person while keeping their attempt order intact is what allows both.
- **Only student attempts count.** Staff previewing or testing a draft, sometimes
  deliberately answering wrong to check the grading, and anyone practicing without being on
  the roster, must be excluded, or their intentional wrong answers would masquerade as real
  confusion.
- **An attempt on a question that is identical, word for word, to that same person's
  immediately prior attempt should be excluded from the retake-pattern flags.** Resubmitting
  with no actual change is not a genuine second try at the question and would manufacture a
  false "kept giving the same wrong answer" signal out of nothing.
- **A retake submitted only moments after the previous one should also be excluded from the
  retake-pattern flags, even though it still counts toward whether the student eventually got
  it right.** A quick brute-force resubmission says nothing about what the student actually
  believes the answer is; real reconsideration takes more than a moment.
- **Ranking must be normalized within each answer type.** A demanding answer format (many
  options to choose from correctly, or ordering many things at once) is naturally missed far
  more often purely because of its structure, with no bearing on question quality; comparing
  it directly against a simple choose-one question would let hard-but-fine questions
  permanently bury the genuinely broken ones.
- **The "keeps changing answers" flag should be suppressed on the same demanding answer
  formats it does not apply well to**, since a huge space of possible wrong answers makes
  landing on a different wrong answer each time the expected behavior, not a sign of real
  confusion.
- **If a question was edited after some attempts were already recorded, and answers are only
  aligned to questions by position rather than a stable identifier, historical attempts can
  silently be attributed to the wrong (edited) version of the question.** The report should
  surface a warning whenever it detects a mismatch between an assessment's current questions
  and the shape of the attempts on file, rather than silently analyzing misaligned data as if
  it were trustworthy.
- **A flag is evidence for a mentor to weigh, not an automated verdict.** The report's whole
  purpose is to save a mentor's attention, not replace their judgment; every flagged question
  should show its full underlying numbers so a human can decide whether it is really a
  problem.

## What it needs to remember

Nothing new: this reads existing attempt history from `training-self-assessments.md` and
computes everything fresh each time it is viewed. It writes nothing back and stores no
separate analysis records.

## What the screen looks like

```
+----------------------------------------------------------+
| Item analysis: Safety Orientation                          |
+----------------------------------------------------------+
| Q4  Miss rate 62%   [Same wrong answer]   [drill down]     |
| Q7  Miss rate 40%   [Top scorers miss more] [drill down]   |
| Q2  Miss rate 15%   (no flags)                              |
+----------------------------------------------------------+
| Q4 detail: 18 missed, 14 picked "Option B"                  |
+----------------------------------------------------------+
```

## How to check it works

- [ ] Open the report for an assessment with enough attempts and confirm it lists questions
      ranked by how strong their flags are, not simply by raw miss rate.
- [ ] Drill into one flagged question and confirm the underlying numbers that produced the
      flag are shown, not just the flag itself.
- [ ] Confirm a question with very few attempts on record shows no flags at all, rather than
      a flag based on too little data to mean anything.
- [ ] Negative check: confirm no screen in this report shows a student's name, account, or
      any way to identify who answered a specific way.

## Related

- `training-self-assessments.md`: the attempt history this report reads.
- `../roles-and-access.md`
