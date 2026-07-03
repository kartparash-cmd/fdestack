---
name: scope
description: |
  Force a tight scope for a customer problem: the wedge (smallest thing buildable that proves core
  value), BINARY success criteria, explicit non-goals, and the value frame (economic lever + headline
  number + sensitivity). Vague answers become HIGH unknowns, not scope. Run after /discovery, before
  /poc.

  Proactively invoke when the user asks "what should we build first", "what's the wedge", "scope
  this", or describes a build they want to start for a customer. Usage: /scope <name> <problem>.
---

# /scope

Commit to value before committing to code.

## Step 0 — Resolve ops repo + engagement

Same resolution as /discovery (`$FDE_OPS` else `~/fde-ops`; `customers/<name>/` or
`practice/<name>/`). First arg = engagement name, rest = the problem statement (or pull the real
problem from the latest discovery file if omitted).

## Step 1 — The discovery gate (soft)

```bash
ls "$DIR"/discovery-*.md 2>/dev/null | wc -l
```
If **zero** discovery files: warn loudly — "Scoping without discovery means scoping the STATED
problem. Recommended: /discovery first." Log the override in the scope doc's header
(`gate: discovery-missing, user-overrode`). Proceed only if the user confirms. (Gates are
warn-and-log until an ops repo has 3 completed engagements — the workflow earns hard gates by
being right, not by decree. Exception: the /poc design gate and /ship audit gate are always hard.)

## Step 2 — The wedge question

Ask (or derive from discovery): **"What is the smallest thing buildable THIS WEEK that proves the
core value to the economic buyer?"** Reject platform-shaped answers. A wedge has one user, one
workflow, one measurable outcome.

## Step 3 — Force the four scope elements

Draft `scope.md` with exactly these sections; push back on the user until each passes its test:
1. **Wedge statement** — one sentence, names the user and the workflow.
2. **Binary success criteria** — 2–4 criteria, each pass/fail testable by a stranger.
   "Improve matching" fails. "≥95% match rate on the March invoice sample, measured by
   `evals/run.py`" passes. Every criterion names its measurement.
3. **Non-goals** — ≥2, each *falsifiable* (someone could plausibly have expected it). "Not
   world-class UI" is filler; "no write-access to the ERP in v1" is a non-goal.
4. **Value frame** — the economic **lever** (capital / labor / risk / speed / compliance), a
   **headline number** (from discovery or an explicit assumption), and a **low/expected/high
   sensitivity** line. If no number exists: grade economics ≤2, add "get the number" as HIGH
   unknown, and frame with an assumption clearly marked `ASSUMPTION`.

Anything vague after two rounds of pushback → `unknowns.md` as HIGH with the question that would
resolve it. Vagueness is recorded, never smuggled into scope.

## Step 4 — Grade, commit, report

Append the judgment grade (1–5 + one line of evidence each): **customer clarity** · **economic
relevance** · **risk ownership** (does the scope name what could kill it and who owns each risk?).
Warn-conditions that force a written override note if unmet: no named lever · zero measurable
criteria · no stakeholder owner for the wedge · no falsifiable non-goal.

```bash
cd "$OPS" && git add -A && git commit -m "scope(<name>): <wedge one-liner>"
```
Report ≤10 lines: the wedge, the criteria, the headline number, grades, and what /poc should build
first. Append any transferable insight to `learnings.jsonl`.
