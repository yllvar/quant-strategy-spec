---
name: strategy-spec
description: Turn a one-line trading idea into a falsifiable written spec before any code — universe, signal formula, entry/exit, position sizing, rebalance frequency, costs, benchmark, and the result that would reject the idea. Use when a user has a vague strategy idea and wants it pinned down, or before starting any backtest implementation.
license: MIT (code) / CC BY 4.0 (prose) — see LICENSE.md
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

## References

- `references/workflows.md` — the idea→spec→backtest→paper pipeline this skill is step 1 of.
- `references/checklist.md` — Hypothesis/Data groups the spec must satisfy.
- `references/glossary.md` — plain-English terms, when present.
