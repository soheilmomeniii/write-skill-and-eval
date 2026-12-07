# write-skill-and-eval

An agent skill that turns one repeating job into a skill, then tests it.

Do the job once. Write one page for that one job. Grade later runs pass or fail, from failures you have already seen, not from a score. Keep a change only when the pass rate goes up and no case that used to pass now fails.

Skip it for a one-off. If the check is a count, a match, or a required field, the grader is a script.

The method follows Greg Isenberg, "How to get dangerously good with AI agents", parts 3 and 4 (3 Dec 2026).

## Install

```
npx skills add soheilmomeniii/write-skill-and-eval
```

## What is in it

```
skills/write-skill-and-eval/
  SKILL.md
```
