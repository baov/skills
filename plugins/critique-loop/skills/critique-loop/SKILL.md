---
name: critique-loop
description: Challenges and critiques a deliverable (text, plan, code, idea, pitch) in an autonomous critique-and-fix loop, with no pause between iterations, rotating Edward de Bono's thinking hats. Every pass checks its findings against real evidence, not reasoning alone. 10 iterations by default; the user can set the number ("critique-loop 5", "iterate 5 times", "jusqu'à 5 fois"). Stops early when a pass finds no defect that changes the result. Use when the user says "critique loop", "iterate on this", "challenge and improve this", "stress-test this N times", "challenge ça", "critique ça", "challenge et critique", "fais une boucle de N itérations". Not for a single quick opinion ("what do you think?", "que penses-tu ?").
argument-hint: "[target] [N]"
---

# Critique loop

Challenge and critique a deliverable, fix it, and repeat, without pausing between iterations. Then hand back the best version and what is still fragile.

A critique that only restates objections is worthless: every pass must **test** something.

## Setup

- **Target**: what the user points to. If they point to nothing, the last thing produced in the conversation. Never ask which one.
- **Iterations**: 10 by default. If the user gives a number ("critique-loop 5", "iterate 5 times", "jusqu'à 5 fois"), use it. It is a ceiling, not a goal.
- Do not ask questions before starting, and do not stop between iterations to ask for validation.

## One iteration

1. **Pick a hat** (the blue hat's job, see below).
2. **Critique** the current version through that hat only. When the host can run a subagent, have the critique done by a fresh subagent that sees only the current version: no history, no previous versions, no reasoning behind them. Otherwise, critique as if you were seeing it for the first time. Look at what is said, at what is **missing** (blind spots) and at the **method** (sample, period, query, regex).
3. **Verify on evidence**, whatever the hat: read the file, grep, run the code or the tests, re-run the count, query the data, open the cited source, search the web. Reasoning alone is not verification. Give each finding a verdict:
   - **holds**: the evidence confirms it is fine;
   - **wrong**: the evidence shows a defect;
   - **cannot be tested**: design choice, user intent, opinion. Do not stop on it; keep it for the final report.
4. **Fix** the defects that are wrong and change the result.
   - Local files, plans and pages this session wrote or was asked to edit are edited directly.
   - Anything other people will see (an issue, a PR or chat comment, a wiki page, an email, a message) is only drafted and shown to the user, never posted or sent.
5. **Compare** with the best version so far and keep the better one. A fix that breaks something an earlier pass got right is rolled back.
6. **Log** one line: `Iteration N · <hat>: <what was found> → <verdict> → <what changed>`.

Do not repeat an objection already settled in an earlier pass. If a tool is missing or blocked, say so in the report instead of guessing.

## The hats

| Hat | Critique angle | When |
|---|---|---|
| Black | Risks, flaws, errors, gaps in logic, contradictions | Every cycle |
| White | Facts and claims: is each one true and sourced? | Every cycle |
| Green | Alternatives: a simpler or better way to reach the same goal | Every cycle |
| Yellow | Strengths: what works and must not be lost in the next fixes | Every cycle |
| Red | Gut feeling: how a human reader or user will feel about it | Only when the deliverable is meant for people (pitch, post, email, UX) |
| Blue | Steering: picks the next hat and decides when to stop | Not a critique pass: it runs the loop |

The blue hat starts with black and adapts the order to what the previous passes found. Hats are a tool for changing angle, not a checklist: never run a pass only to cover a hat.

## When to stop

- **Early stop**: stop as soon as a full pass finds no defect that changes the result (an error, a gap in logic, a contradiction, a false or unsourced claim). Style and wording preferences do not count. Say why the loop stopped.
- Otherwise, stop at the iteration count.

## Output

Short, in the user's language.

1. The iteration log, one line per iteration.
2. Why the loop stopped (early stop or count reached), with iterations used: `k / N`.
3. The final version (the best one, not necessarily the last), plus where each fix was made. Drafts meant for other people are shown here, marked as not sent.
4. What is still fragile: the defects that remain, the limits of the evidence, and the blind spots of a loop where the same model critiques and fixes.
5. To decide: each finding that cannot be tested, tagged `[Likely]` or `[Guessing]`, with the precise question the user must answer.
