---
name: poc
description: |
  Build the proof-of-concept for a scoped engagement — but design first: this skill HARD-REFUSES to
  write code until a design memo exists (architecture, data flow, eval plan, integration points).
  Builds throwaway-grade code in the engagement's poc/ dir, then writes what it learned back to
  decisions.md, stack.md, and learnings.jsonl so /ship can rebuild clean without reading POC code.

  Proactively invoke when the user wants to start building for a customer, says "let's prototype",
  "build the poc", or references proving feasibility. Usage: /poc <name> [--purpose feasibility|demo].
---

# /poc

Prove the wedge. Design first, build second, learn always.

## Step 0 — Resolve + gates

Resolve ops repo and engagement dir as in /discovery. Then:
- **Scope gate (soft):** no `scope.md` → warn ("a POC without binary criteria proves nothing —
  /scope first"), log override if the user proceeds.
- **Design gate (HARD, always):**

```bash
[ -f "$DIR/design.md" ] && echo DESIGN_OK || echo DESIGN_MISSING
```
If `DESIGN_MISSING`: **do not write a line of code.** Produce `design.md` WITH the user first.

## Step 1 — The design memo (if missing)

One page, four sections — this is the artifact an interviewer or client architect probes:
1. **Approach choice** — RAG / agent / workflow / fine-tune / rules, and one honest paragraph on why
   this one and not the runner-up (name the runner-up).
2. **Architecture & data flow** — components, arrows, where customer data enters/exits, what's
   stubbed in the POC vs real.
3. **Eval plan** — how the binary criteria from scope.md will be MEASURED (cases, metric, threshold).
   A POC without an eval plan is a demo, not a proof.
4. **Integration points** — what the production version must touch (auth, data sources, deploy
   target) that the POC deliberately fakes. Name each fake.

Grade it (1–5 + evidence): **technical feasibility** · **economic relevance** (does the design serve
the scope's lever?) · **evidence quality**. Commit `design.md` before proceeding.

## Step 2 — Build

Build in `$DIR/poc/` only. Throwaway-grade is CORRECT here: hardcode, stub, fake — but every fake
must match design.md §4. Keep a running `poc/NOTES.md` of surprises as you build (dead APIs,
data messier than claimed, latency walls). Target: the wedge demoable end-to-end, criteria from
scope.md runnable even if failing.

## Step 3 — Run the eval plan

Execute design.md §3 against the POC. Record actual numbers in `poc/RESULTS.md` — including
failures. A POC that honestly fails a criterion is a *successful* POC (it bought the answer cheap).

## Step 4 — Learnings writeback (the point of the whole skill)

The POC's value is what it taught, not its code. Write back:
- `decisions.md` — approach decisions made/changed, each with its because-clause.
- `stack.md` — what you now know about their systems that discovery didn't.
- `learnings.jsonl` — anything transferable to other engagements.
- `unknowns.md` — strike resolved unknowns (dated), add new ones the build surfaced.

/ship will rebuild from scope + design + these files **without reading poc/ code** — so if it isn't
written down here, it didn't happen.

## Step 5 — Commit + report

```bash
cd "$OPS" && git add -A && git commit -m "poc(<name>): <wedge> — <pass/fail summary>"
```
Report ≤10 lines: what runs, eval numbers vs criteria, top 3 things learned, what /ship must do
differently, and the demo path (`how to show this to the customer in 2 minutes`).
