---
name: strategy-spec
description: Turn a one-line trading idea into a falsifiable written spec before any code — universe, signal formula, entry/exit, position sizing, rebalance frequency, costs, benchmark, and the result that would reject the idea. Use when a user has a vague strategy idea and wants it pinned down, or before starting any backtest implementation.
license: MIT (code) / CC BY 4.0 (prose) — see LICENSE
---

# Strategy spec

## When to use / when not

- Use when: an idea exists but is not yet testable; or a backtest is about to be written without a written hypothesis.
- Do not use for: implementing the backtest itself (use `honest-backtest`); extracting rules from an existing paper (use `paper-to-rules`); explaining a known strategy (use `strategy-explainer`).

## Workflow

1. **Ask only what you cannot answer sensibly yourself**, one question at a time: universe, signal, entry/exit, sizing, rebalance, costs, benchmark, rejection criterion. Propose sensible defaults and let the user override.
2. **Name the other side of the trade.** Who loses, why do they accept it, and why hasn't it been arbitraged away? No economic story = probably data-mined; say so.
3. **Write the spec** from `assets/spec-template.md` to the user's project (e.g. `research/<short-name>-spec.md`): hypothesis in one sentence, rules precise enough to code, data needs with point-in-time/publication-lag notes, costs assumption, benchmark, rejection rule written *before* results.
4. **Round parameters only.** Default/round numbers (252, 0.2, 10 bps) or parameters chosen on training data only — never fitted to the full sample.
5. **Hand off.** The spec is the contract for `honest-backtest`; do not start coding inside this skill past a throwaway sanity check the user explicitly asks for.

## Rules

- Hypothesis and rejection criterion are written **before** any test run.
- Count and log every variant tried from the first run (see `references/checklist.md`).
- Educational only, not financial advice.

## Worked example

Filled spec header: 'Hypothesis: 1-week losers rebound vs winners because of liquidity overshoot. Universe: 30 liquid stocks, point-in-time. Rejection: net hold-out t-stat < 2 or dies at 2x costs. Variants logged from #1.'

## Decision table

| Situation | Action |
|---|---|
| Request matches this skill's description | Follow the workflow above |
| Request fits a sibling skill better | Route there (see *When to use / when not*) |
| Run under `--synthetic` looks brilliant | Leakage/bug hunt before any real-data claim |
| Inputs missing (market, size, dates) | Ask one question; otherwise use stated defaults and say so |

## Failure modes

Spec written after seeing results; no rejection rule; fitted parameters presented as hypothesis; no counterparty story.

## Troubleshooting

- **Skill doesn't fire** — phrase the request like the examples in the README, or invoke `/strategy-spec` directly; check it is installed at `~/.claude/skills/strategy-spec/SKILL.md`.
- **Conflicting skill fires** — see *When to use / when not* above for the routing boundary.
- **Missing context** — add your market, account size, coding/maths level and time horizon; most weak answers are weak prompts.

## References

- `references/workflows.md` — the idea→spec→backtest→paper pipeline this skill is step 1 of.
- `references/checklist.md` — Hypothesis/Data groups the spec must satisfy.
- `references/glossary.md` — plain-English terms, when present.
