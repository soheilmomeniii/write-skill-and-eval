---
name: write-skill-and-eval
description: Write one agent skill for one repeating job, then test it with pass/fail cases before any change is kept. Use when someone says "make a skill", "add an eval", "this job keeps going wrong", or "can a cheaper model do this".
---

# Write a skill and its eval

Source of the method: Greg Isenberg, "How to get dangerously good with AI agents", parts 3 and 4 (3 Dec 2026). This file is the procedure. Do not copy another skill's content. You may copy its layout.

This skill does not grant autonomy. It does not send, pay, delete, post, or change another agent's profile, model, or routines.

## When to use it

Use it for a job an agent already repeats. Skip it for a one-off.

If the check is "does this match a file, a page, or a number", the eval is a script. Do not hire a model to grade that.

## 1. Do the job once, then write the skill

Do not start from a blank page. Do the job once with the agent that owns it. Correct it until the result is right. Then write the skill from that run.

Save `skills/<name>/SKILL.md`, one page, one job. A skill that does two jobs does both badly.

```yaml
name: the-job
description: One sentence that uses the words a person actually says when they ask for this job.
```

Body, in this order:

1. When to use it, and when not to.
2. Steps, in order. On any hard rule, write the reason in the same sentence. "Never estimate a number, because people forward this" beats "Never estimate a number".
3. Before you finish: the checks that must pass.
4. Mistakes to avoid: one dated line per correction from the real run. Add a line each time a later run is corrected.

Put three loved examples, a template, or a script in the same folder when they teach more than another paragraph.

The description is how the agent decides to use the skill. Write it as the spoken request.

## 2. Prove the skill in a blank session

Open a new session that cannot see the chat where you wrote the skill. Ask for the job in the words from the description. If you have to add context in the chat, that context belongs in the file. It is not finished until the blank session comes back right.

## 3. Read past runs before you write a test

Open up to the last 30 real runs of this job, including the steps, not only the final text. Mark each pass or fail and write one line on what went wrong.

Stop when the same four or five failures keep appearing. Those failures are the only questions the grader is allowed to ask.

If you find fewer than 10 real runs, do not invent cases. Write down the count, keep every real run you have, and say the eval is thin. A made-up case teaches the skill to pass a test nobody asked for.

## 4. Save cases, and lock some away

Each case is a folder of real work:

```text
skills/<name>/evals/cases/2026-12-01/
  input.md     what was asked, plus the files or links it needed
  great.md     the version a person actually accepted
  notes.md     why it was good, or how it failed
```

At least a third of the cases are hard, including runs the agent got wrong. If every case is easy, a pass means nothing.

When you have at least 8 cases, move 5 of them to `evals/holdout/`. Do not open those while tuning. If you have fewer than 8, hold none back and say so.

## 5. Grade with pass or fail

`evals/grader.md` has 3 to 6 questions. Each one comes from a failure you saw in the runs. Each answer is PASS or FAIL plus one sentence. If the grader is unsure, it is a FAIL. No 1 to 5 scale.

Who grades:

- A script, when the question is a count, a match to a source, a required field, or a test that already exists.
- A model from a different provider than the one that did the work, when the question is judgment. A model goes easy on its own output. Name both providers in `results/`.

Before you trust a model judge, grade 10 results yourself. Where you disagree, rewrite the question until you mostly match. Skip this only when the grader is a script.

For writing or design, you may also hand the judge the old output and the new one without saying which is which, and ask which is better.

## 6. Run it, then keep or undo

Run the skill on every case in `evals/cases/`. Run each case 3 times. Agents do not give the same answer twice. Record the pass rate, the spread, the cost, and the time in `evals/results/<date>.md`.

Keep a change only when both are true:

- the pass rate went up
- no case that was passing now fails

A higher score that breaks a case that used to pass is a fail. Undo it. This is the rule that stops an impossible bar (nothing can pass) and a sloppy bar (the score rose because one case improved and another got worse).

A small rise that doubles the cost is not worth keeping. Write the cost next to the score so that choice is visible.

When a real run fails later, add that run as a case so the next eval catches it.

To delete a step, run the eval with the step and without it. If the pass rate does not move, the step does not earn its place. Remove it.

## 7. The overnight loop

Only after the cases and the grader are stable. The agent may edit `SKILL.md` and nothing else. Cases and the grader stay locked. If it can edit the test, it will make the test easier.

Repeat up to 20 times:

1. Run the eval. Record the pass rate.
2. Read the failures. Pick the most common one.
3. Make one small change to the skill.
4. Run the eval again. Keep the change only if the rule in section 6 passes. Otherwise undo it.
5. Add a line to `evals/log.md`: what you tried, the pass rate, the cost, kept or undone.

Stop early if the pass rate reaches 95 percent. Then run the holdout cases once. Report that number separately. Do not tune on it.

A timeout or a dead page may be retried once. Any other failed check is not retried on the same path. Hand over the error, the input, and the page or file. Do not save an output that failed the grader.

## Finished

You are done when all of these exist:

- `SKILL.md` passed a blank session
- `evals/grader.md`
- the case folders, and holdout folders if you had enough runs
- one `evals/results/<date>.md` with pass rate, spread, cost, and time
- `evals/log.md`
- a short report: how many real runs you read, the repeated failures, the pass rate, the holdout rate, and what you could not test

## Mistakes already seen

- 6 Dec 2026: requiring every test period to be positive meant almost no change could pass, because the original rule itself failed two periods. A bar nobody can clear is not an eval.
- 6 Dec 2026, same run: five of twenty attempts repeated a change already tried. Read the log before proposing a change.
- Dec 2026: a writer model invented quotes. Exact-quote work is graded by a script against the source, or by a different provider, never by the writer.
- Dec 2026: a model goes easy on its own writing. The writer and the grader do not share a provider.
