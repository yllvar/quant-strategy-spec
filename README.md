# strategy-spec — Claude skill

Turn a one-line trading idea into a falsifiable spec (universe, signal, sizing, costs, rejection rule).

A Claude Agent Skill: `SKILL.md` instructions plus bundled references
(and, for code skills, runnable Python). Built by the skill factory from the
cleaned course repo; see `NOTICE` for source attribution and licences.

## Install

```bash
git clone https://github.com/yllvar/quant-strategy-spec.git ~/.claude/skills/strategy-spec
```

Or copy this directory into a project's `.claude/skills/strategy-spec/`.

## Use

Ask Claude for the task in `SKILL.md`'s description (e.g. "Turn a one-line trading idea into a falsifiable spec (universe, signal, sizing, costs, rejection rule)."), or
invoke it directly as `/strategy-spec` in Claude Code.

## Layout

- `SKILL.md` — trigger description + workflow (read when the skill fires)
- `references/` — detailed material, loaded on demand
- `scripts/` — runnable code (code skills only); `--synthetic` runs offline
- `assets/` — templates (when present)
- `evals/` — trigger and task test cases

## Licence

Code: MIT. Prose: CC BY 4.0. See `LICENSE.md` and `NOTICE`.
Educational only, not financial advice.
