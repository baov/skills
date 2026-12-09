---
name: challenge
description: >
  Bounded challenge-and-critique loop on the last proposal (or a named target): each pass tests one
  claim against real evidence, fixes the artifact, and the loop stops early when two consecutive
  passes find nothing wrong. Use only when the user types /challenge [target] [N]. For a deeper loop
  in natural language ("challenge ça", "critique ça, jusqu'à N fois"), use critique-loop instead.
  No questions between passes. Not for a single quick opinion ("que penses-tu ?").
argument-hint: "[target] [N]"
---

# Challenge — verified critique loop

A critique that only restates objections is worthless. Every pass must **test** something.

## Inputs

- **Target** — the argument if given, else **the last proposal Claude produced in this conversation**
  (answer, analysis, plan, page). Never ask which one. If there is no argument and no proposal in the
  conversation, say so in one line and stop: there is nothing to challenge.
- **N** — the max number of passes: the number in the request ("jusqu'à 5 fois", "10 itérations"),
  else **10**. N is a ceiling, not a goal.

## The loop (no pause, no question between passes)

For pass `i` = 1 … N:

1. **Pick one claim** of the target that would hurt most if wrong: a number, a "no skill covers X",
   a root cause, a ranking, an assumption about the user. Prefer claims never checked yet.
   Also look at what is **missing** (a blind spot) and at the **method** (sample, period, regex).
   Right after a fix, the next claim is **the fix itself**: re-read it, a fix is unverified until then.
2. **Verify on evidence**: read the file or skill, grep, re-run the count, query the data, re-read the
   source you cited. Reasoning alone is not verification.
3. **Verdict**: *holds* / *wrong* / *cannot be tested*.
   - *wrong* → **fix the artifact now**. Local files, plans and pages this session wrote or was asked
     to edit are edited directly. Anything addressed to other people (Jira, GitLab, Teams comments,
     Confluence comments) is only drafted as a preview, never posted.
   - *cannot be tested* (design choice, user intent, opinion) → do not stop; keep it for the report.
4. **One line** of progress: `Pass i — claim — verdict — what changed`.
5. **Stop early** only after **two consecutive passes** find nothing wrong. A pass tests one claim, so
   one confirmed claim says nothing about the others. Re-checking a fix does not count toward the two.
   Do not repeat an objection already settled.

If a tool is missing or blocked, say so in the report instead of guessing.

## Final report (short, in the user's language)

- **Passes used**: `k / N`.
- **Holds**: what survived verification.
- **Changes**: what was wrong and is now fixed (where).
- **Remaining biases**: limits of the evidence, and the fact that the same model critiques and fixes.
- **To decide**: untestable objections, each tagged `[Likely]` or `[Guessing]` with the precise question.

No tables, no justification of each pass: the progress lines already carry them.
