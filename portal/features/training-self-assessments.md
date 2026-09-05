# Self-assessments (question sets with grading)

**Who uses it:** students, parents, mentors, admins
**Part of:** Team Portal
**Builds on:** requirements-engine.md

## Why it exists

The team runs a set of short knowledge checks (safety rules, team expectations, how to use
various tools) that a student has to pass to satisfy a training requirement. Doing this on
paper or through a generic external form meant no automatic pass/fail, no way to require a
student retry a topic they got wrong, and no history of who has actually passed what. This
feature is a self-contained assessment engine built into the portal: staff author a set of
questions with an answer key, students take it as many times as they need to pass, and a
pass can automatically satisfy a membership requirement.

## What it does

- Staff create an assessment: a title, a description, a passing score, and a list of
  questions of several types (choose one, choose several, short written answer, a longer
  written answer, a matching exercise, or put a list in order).
- A published assessment is open to every student; a draft is visible to staff only, for
  building and testing before release.
- A student can retake a published assessment as many times as they want; a passing attempt
  can automatically mark a linked membership requirement complete.
- Grading happens entirely on the server: the correct answers are never sent to the
  student's browser, before or after they submit, so a technically curious student cannot
  find the key by inspecting the page.
- After submitting, a student learns their score and pass/fail, and which specific questions
  they got wrong, but never the correct answer to a question they missed.
- One assessment can require an earlier one be passed first (a prerequisite), locking it on
  the training menu until that earlier one is done.
- A set of related assessments can be grouped into a pool, where a single membership
  requirement is satisfied once a student has passed any few of them (for example, any 3 out
  of a themed set of 10), rather than needing to pass every single one.
- When an assessment needs a content refresh, staff replace it with a new version rather
  than editing it in place, which keeps the old version's attempt history intact while
  routing new attempts to the updated one; a student who already passed the old version
  keeps credit through the new one automatically.
- Parents can take a published assessment for their own practice; it records nothing toward
  any student's membership requirement.

## How it flows

1. Staff create an assessment: a title, description, passing score, and a list of questions of several types, then publish it when ready.
2. A student opens a published assessment from their training menu, unless it has a prerequisite they have not passed yet, in which case it stays locked, and answers each question.
3. When they submit, grading happens immediately and entirely behind the scenes, so the correct answers are never available anywhere the student's browser can see them, before or after submitting.
4. The student learns their score and pass or fail right away, and which specific questions they got wrong, but never what the correct answer to a missed question actually was.
5. If they did not pass, they can retake the assessment as many times as they want until they do.
6. A passing attempt automatically marks the linked membership requirement complete; if several assessments are grouped into a pool, passing any few of them satisfies the shared requirement, and a partial pass shows as visible progress rather than looking all or nothing.
7. A parent can take the same published assessment for their own practice, but nothing from their attempt is ever recorded toward any student's requirement.
8. If staff need to refresh the content later, they publish a new version rather than editing the old one, and a student who already passed the old version is automatically shown as credited on the new one.

## Rules and edge cases

- **Grading is always exact, with no partial credit, for every question type.** A choose
  several question requires selecting precisely the right set; a matching or ordering
  question requires every single position correct. This keeps grading simple and completely
  predictable, at the cost of an all-or-nothing feel on the harder question types.
- **A pool-style requirement must always be recounted from actual passes, never trusted from
  the mere existence of a completion record.** See `requirements-engine.md` for why: a
  system that only checks "is there a record at all" can be tricked into reading a single
  pass as if the whole pool requirement were satisfied.
- **Retaking is unlimited by design.** The team's philosophy is that a student who eventually
  gets the material right should get credit; there is no penalty tracked for the number of
  attempts, though see `training-item-analysis.md` for how attempt patterns are used to spot
  bad questions rather than penalize students.
- **Optional format rules on a short written answer (like "must be a number" or "must be under
  50 characters") must never be written in a way that gives away the correct answer.** A
  format rule should constrain what KIND of answer is acceptable, never the specific value
  that happens to be correct; a rule like "must equal 40" when 40 is the answer hands a
  student the answer before they even attempt the question.
- **Replacing an assessment starts its new version as a draft**, so staff can review it
  before it goes live, and it deliberately gets a fresh identity for its questions rather
  than assuming the new version's question order lines up with the old one's history.
- **A parent's attempt is recorded for practice tracking only and never creates or affects
  any student's completion record.** Parents also never see a prerequisite lock; every
  published assessment is open to them.
- **Randomizing the order questions or answer choices appear in is a display-only
  convenience.** It never changes which answer is graded correct; a submitted answer is
  always mapped back to its real, unshuffled identity before grading.

## What it needs to remember

- **An assessment**: its questions (each with a type, its answer key, and any optional
  format-only input rules), a passing score, a draft/published/archived status, an optional
  prerequisite, and an optional link to an older version it replaces.
- **An attempt**: who took it, their answers, their score, whether they passed, and when.

## What the screen looks like

```
+----------------------------------------------------------+
| Training: Safety Orientation           Passing score: 80  |
+----------------------------------------------------------+
| 1. Choose one: What should you do if... ?                 |
|    ( ) Option A   ( ) Option B   ( ) Option C              |
+----------------------------------------------------------+
|                                          [Submit]           |
+----------------------------------------------------------+

Result:
+----------------------------------------------------------+
| Score: 70%   Not passed                                    |
| You missed questions 2 and 5.               [Try again]    |
+----------------------------------------------------------+
```

## How to check it works

- [ ] Publish an assessment, take it as a student, and confirm a passing score marks the
      linked requirement complete immediately.
- [ ] Fail on purpose and confirm you can see which questions were wrong, but not what the
      correct answer was.
- [ ] Set a prerequisite on a second assessment and confirm it is locked until the first one
      has been passed at least once.
- [ ] Build a pool of several assessments requiring "pass any 3," pass exactly one, and
      confirm the linked requirement shows partial progress ("1 of 3 passed") rather than
      either fully done or fully undone.
- [ ] Replace a published assessment with a new version and confirm a student who already
      passed the old one is shown as already credited for the new one.
- [ ] Negative check: as a student, inspect the page's underlying data after loading a
      question and confirm no correct-answer information is present anywhere in it, even
      before you submit an answer.

## Related

- `training-student-authored-assessments.md`: students building their own assessments for
  staff to review and publish.
- `training-item-analysis.md`: a mentor-facing report built on attempt history from this
  feature.
- `requirements-engine.md`: how a pass turns into a completed membership requirement.
