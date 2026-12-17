---
name: perf-audit
description: >
  Diagnostic performance audit of a named target: measure a reproducible baseline, profile the real
  bottleneck, state a falsifiable hypothesis above the measured noise, then stop and wait for
  approval before any code change. Use only when the user types /perf-audit [target]. Not for a
  casual remark about speed.
argument-hint: "[target]"
---

# Perf audit — proof over vibes

A measurement proves. An intuition does not. Never start from a generic optimization checklist
(images, cache, API, "make it faster"). Start from a concrete symptom or a declared target.

## Inputs

- **Target** — the operation or user scenario named after `/perf-audit`. If the argument is missing,
  or neither a symptom nor a metric is clear, ask one question and stop. Do not run anything yet.

## Guardrails

- No optimization without profiler or measurement evidence.
- No synthetic micro-benchmark disconnected from the real scenario.
- One measured change at a time. No opportunistic refactor.
- A gain inside the baseline noise is a zero gain: revert it.
- No correctness or readability trade-off unless the user explicitly accepts that trade-off.
- No commit and no push unless the user explicitly asks.
- The report stays in the chat. Write a report file into the target project only when the user asks.
- If a tool is missing or blocked, say so in the report instead of guessing.

## Workflow

Default mode is diagnostic. Run steps 1–5, then **stop**. Edit code only after the user explicitly
approves that specific fix.

1. **Scope.** Name the real operation or user scenario, the metric (latency p50/p95, wall time,
   memory, bundle or payload size, build time), and the numeric target if one was given. If neither
   the symptom nor the target is clear, ask before running anything.
2. **Reproducible baseline.** Lock the conditions: same machine, same dataset, same command, and a
   production build when that is what users run. Warm up, then at least 5 runs. Report the median
   and the spread, plus the exact commit, environment, and commands.
3. **Profile the bottleneck.** Use the profiler that matches the stack (`node --cpu-prof`, cProfile,
   Lighthouse or DevTools, `EXPLAIN ANALYZE`, or the equivalent). Rank the costs. Work only on what
   materially moves the target metric.
4. **Hypothesis and success bar.** Before any edit, state: "X accounts for Y% of the metric;
   changing Z should yield a gain larger than the measured baseline noise." The success bar is a
   number above that noise.
5. **Stop for approval.** Present the baseline, the bottleneck evidence, and one proposed minimal
   isolated fix. Wait. This is the end of the default run.

After an explicit go-ahead, and only for the fix just approved:

6. **Minimal isolated fix.** One change, on a dedicated branch or worktree.
7. **Re-measure and check non-regression.** The same benchmark command, dataset, and run count,
   then the project's test suite or harness.
8. **Keep or revert.** Keep the change only when the gain exceeds the baseline noise and every
   functional check stays green. Otherwise revert and record why. If the numeric target is still
   unmet, at most one second pass on the next bottleneck: a new hypothesis, presented in chat, and
   another wait for approval before that second edit. Then stop, even if the target is still unmet.
9. **Before/after report, in chat.** Required once a change has been measured. No report file in
   the target project unless the user asks. Include:
   - a table with metric, baseline, after, delta, spread, and run count;
   - the exact commands used;
   - what was tried and rejected;
   - a **Checks not performed** section.
