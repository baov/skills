# skills

A collection of Claude Code skills by baov. Each skill is a separate plugin, so you install only the ones you want.

## Skills

| Skill | What it does |
|---|---|
| [ikig-ai-business](plugins/ikig-ai-business/skills/ikig-ai-business/SKILL.md) | Generates AI business ideas from your Ikigai (what you love, what you're good at, what the world needs, what you can be paid for), one multiple-choice question at a time. It checks the market on the web with sources, scores a short-list of three and runs it through a Blue Ocean ERRC grid. |
| [ruthless-mentor](plugins/ruthless-mentor/skills/ruthless-mentor/SKILL.md) | A ruthless mentor that sugarcoats nothing. It challenges your assumptions, points out your blind spots and tells you bluntly, and exactly why, when an idea or reasoning is weak, until it holds up. |
| [mcq](plugins/mcq/skills/mcq/SKILL.md) | Clarifies a request with you through multiple-choice questions (MCQ) before doing the work: one question at a time until the subject is clear, with a recommended option and an "Other" escape hatch. |
| [critique-loop](plugins/critique-loop/skills/critique-loop/SKILL.md) | Challenges and critiques a deliverable in a loop, with no pause between iterations: each pass takes one of de Bono's thinking hats, checks its findings against real evidence, fixes what it finds and keeps the best version. Anything meant for other people is drafted, never sent. 10 iterations by default ("iterate 5 times" to change it), with an early stop when nothing important is left. |
| [challenge](plugins/challenge/skills/challenge/SKILL.md) | The fast version of critique-loop, triggered only by `/challenge [target] [N]`: each pass tests one claim against real evidence (files, counts, sources), fixes it in place, re-checks each fix, and stops after two consecutive passes find nothing wrong. No thinking hats, no critic subagent. |
| [perf-audit](plugins/perf-audit/skills/perf-audit/SKILL.md) | Diagnostic performance audit, triggered only by `/perf-audit [target]`: measures a reproducible baseline, profiles the real bottleneck, states a falsifiable hypothesis above the measured noise, and waits for approval before any code change. The report stays in chat. |

## Custom instructions

Unlike skills, these apply to every answer. Paste them into your assistant's always-on instructions.

| File | What it does |
|---|---|
| [advisor](instructions/advisor.md) | Honest advisor: flaws first, no filler praise, flagged uncertainty, holds its position. For an on-demand, harsher version, see `ruthless-mentor`. |

Where to paste them:
- **Claude Code**: `~/.claude/CLAUDE.md` (all projects) or `CLAUDE.md` at a repo root.
- **Claude.ai**: Settings → Profile → personal preferences.
- **ChatGPT**: Settings → Personalization → Custom instructions.
- **Cursor**: Settings → Rules → User rules.

## Install

### As a Claude Code plugin

```
/plugin marketplace add baov/skills
/plugin install ikig-ai-business@baov-skills
/plugin install ruthless-mentor@baov-skills
/plugin install mcq@baov-skills
/plugin install critique-loop@baov-skills
/plugin install challenge@baov-skills
/plugin install perf-audit@baov-skills
```

### Manual skill install

Copy a skill folder into your personal skills (`~/.claude/skills/`) or your project's (`.claude/skills/`):

```
cp -r plugins/ikig-ai-business/skills/ikig-ai-business ~/.claude/skills/
```

## See also

- [handson](https://github.com/baov/handson): a strict sparring partner that never writes your code.
- [Proof Over Vibes](https://github.com/baov/proof-over-vibes): a spec-driven workflow for coding agents.

## License

MIT
