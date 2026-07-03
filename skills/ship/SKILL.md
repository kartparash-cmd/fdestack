---
name: ship
description: |
  The production build + proof for an engagement. Cleanroom rebuild from scope.md + design.md +
  decisions.md (deliberately does NOT read poc/ code, so POC shortcuts can't leak into prod). Runs an
  audit gate — praxis if installed, a structured self-audit otherwise — and HARD-BLOCKS completion on
  unresolved critical findings. Produces eval evidence with numbers and a customer handoff runbook.

  Proactively invoke when the user says "productionize", "ship this", "build the real version", or
  the POC has proven the wedge. Usage: /ship <name>.
---

# /ship

The version that works when you're not in the room.

## Step 0 — Resolve + gates

Resolve ops repo + engagement dir. Gates:
- **Inputs gate (soft):** missing `scope.md` or `design.md` → warn + logged override, as usual.
- **Cleanroom rule (HARD, always):** you may read `scope.md`, `design.md`, `decisions.md`,
  `stack.md`, `poc/RESULTS.md`, `poc/NOTES.md` — but **never `poc/` source code**. If the writeback
  was too thin to rebuild from, STOP and tell the user to re-run /poc Step 4 properly. That gap is a
  finding, not an inconvenience.

## Step 1 — Production plan

Extend design.md into a short build plan: the fakes from design.md §4 now get real implementations
(auth, data sources, deploy target, error handling, observability). Every scope criterion maps to an
acceptance test. State where it will run (customer env / your infra / hybrid) and the rollback path.

## Step 2 — Build

Build in `$DIR/ship/` (or the engagement's real repo if one exists — ask). Production-grade means:
errors handled and surfaced (never swallowed), secrets from env not code, structured logs, a
health check, and the eval suite runnable by a stranger with one command.

## Step 3 — The audit gate (HARD)

```bash
command -v praxis >/dev/null 2>&1 || ls ~/.claude/skills/praxis 2>/dev/null
```
- **praxis available:** run it against `$DIR/ship/`. Findings land in `audit.md` verbatim.
- **praxis absent:** run a structured self-audit and write `audit.md` yourself — sections: error
  handling (anything swallowed?), security (secrets, injection, PII paths), reliability (retries,
  timeouts, idempotency), eval honesty (do the tests actually test the criteria?). Each finding:
  severity (CRITICAL/MAJOR/MINOR) + file:line + fix.

**Completion is BLOCKED while CRITICAL findings are unresolved** — fix them, or record an explicit
accepted-risk entry in `audit.md` ("accepted by <user>, <date>, because <reason>"). No third option.

## Step 4 — Prove it

Run the full eval suite. Write `evidence.md`: criteria table (target vs actual, PASS/FAIL), latency
and cost figures if relevant, and one honest paragraph of limitations. **If a scope criterion fails,
/ship reports a failed ship** — it does not quietly re-scope. Renegotiating criteria is /scope's job,
in writing.

## Step 5 — Handoff runbook

Write `RUNBOOK.md` for the customer's team: deploy/start/stop, config, monitoring ("how you know
it's healthy"), the 3 most likely failures + fixes, and who owns what after handoff. The JD line this
serves: *"when you are done, the client has something that works without you."*

## Step 6 — Grade, commit, report

Judgment grade: **evidence quality** · **risk ownership** · **customer clarity** (could their team
run this from the runbook alone?).

```bash
cd "$OPS" && git add -A && git commit -m "ship(<name>): <criteria summary> — audit clean"
```
Report ≤10 lines: criteria table, audit outcome (findings fixed/accepted), where it runs, and the
one-sentence business outcome for the stakeholder update. Append transferable insights to
`learnings.jsonl`.
