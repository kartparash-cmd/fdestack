---
name: operate
description: |
  Own the engagement after (and between) ships: retro (shipped / stuck / learned / next), RAID log
  (risks, assumptions, issues, dependencies), stale-item escalation, and the land-and-expand roadmap
  that turns the first use case into the second. Also the weekly status memo generator — the artifact
  that makes ownership visible to the customer.

  Proactively invoke at the end of an engagement week, after a ship, or when the user asks "where are
  we", "write the status update", "run the retro", or "what do we expand into". Usage: /operate <name>.
---

# /operate

Ownership, made visible and written down.

## Step 0 — Resolve + load

Resolve ops repo + engagement dir. Read everything current: `scope.md`, latest `discovery-*.md`,
`unknowns.md`, `audit.md`, `evidence.md`, prior `retro-*.md` and `raid.md`. This skill has no gates —
you can always take stock.

## Step 1 — Retro

Write `retro-YYYY-MM-DD.md`, four sections, bullets with evidence:
- **Shipped** — what actually landed (link the artifact/commit, not the intention).
- **Stuck** — blockers, each with: how long stuck, who can unblock, what was already tried.
- **Learned** — engagement-specific AND transferable (transferable ones also →`learnings.jsonl`).
- **Next** — ≤3 items, each with an owner and a date. More than 3 means you haven't prioritized.

## Step 2 — RAID log

Create/update `raid.md`: **R**isks (could hurt, hasn't yet — with owner + mitigation),
**A**ssumptions (things treated as true but unverified — each links to an unknown or gets a
verify-by date), **I**ssues (hurting now — with severity + owner), **D**ependencies (waiting on
others — with who + since-when).

**Stale-item escalation:** anything unchanged across 2 consecutive retros gets flagged ESCALATE with
a drafted one-line escalation message the user can actually send. Silent staleness is how
engagements die.

## Step 3 — Status memo (the customer-facing artifact)

Write `status-YYYY-MM-DD.md` in stakeholder language — outcome first, mechanism last:
1. one-line headline (business outcome progress, not activity)
2. progress vs the binary criteria (table, PASS/ON-TRACK/AT-RISK)
3. top risk + what you're doing about it (surfacing a real risk builds trust; hiding it spends it)
4. next step + owner + date
≤1 page. No jargon. This is the doc that makes the buyer feel the engagement is *owned*.

## Step 4 — Land-and-expand (when a ship is live)

Update `expand.md`: the delivered wedge → 2–3 candidate next use cases, each with: the stakeholder
who'd sponsor it, the lever + rough number, and what evidence from the current ship supports it.
Rank by (evidence strength × sponsor access), not by what's fun to build. This section is what
separates senior FDE work from ticket-closing.

## Step 5 — Grade, commit, report

Judgment grade: **risk ownership** · **communication sharpness** (is the status memo outcome-first
and jargon-free?) · **customer clarity**.

```bash
cd "$OPS" && git add -A && git commit -m "operate(<name>): retro + status <date>"
```
Report ≤10 lines: headline, criteria status, escalations fired, top expansion candidate.
