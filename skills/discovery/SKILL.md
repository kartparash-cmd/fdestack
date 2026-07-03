---
name: discovery
description: |
  Process any inbound customer context — call transcript, handoff notes, sales briefing, RFP, raw
  notes — into a structured discovery artifact: stated problem vs REAL problem, stakeholders, stack,
  constraints, unknowns, and context conflicts. Commits to the engagement's git history.

  Proactively invoke when the user pastes meeting notes, transcripts, briefings, or any inbound
  customer document. Triggers: "process this call", "I just had a meeting with", "here are notes
  from", "/discovery <name> <source>". Works for real engagements and practice scenarios alike.
---

# /discovery

Turn raw customer input into the artifact every later phase depends on.

## Step 0 — Resolve the ops repo and engagement

```bash
OPS="${FDE_OPS:-$HOME/fde-ops}"
[ -d "$OPS/.git" ] || { echo "NO_OPS_REPO"; }
```
If `NO_OPS_REPO`: tell the user to run `init-ops` from the fdestack repo first. Stop.

The first argument is the engagement name; everything after it is the source content. Engagement dir:
`$OPS/customers/<name>/` — or `$OPS/practice/<name>/` if the user says this is practice or the name
already exists under `practice/`. Create the dir (with `profile.md` from templates) if new. If no
source content was provided, ask for it — do not invent a transcript.

## Step 1 — Load prior context + learnings

Read (if present): `profile.md`, `stakeholders.md`, `unknowns.md`, the two most recent
`discovery-*.md`, and the last 5 lines of `$OPS/learnings.jsonl`. You are UPDATING a picture, not
starting one. Note the source type for the audit trail: `transcript | handoff | briefing | RFP | notes`.

## Step 2 — Extract the six dimensions

From the source, extract:
1. **Stated problem** — what they SAID, in their words (quote them).
2. **Real problem** — your inference of what actually hurts, with the evidence line that suggests it.
   If stated == real, say so explicitly; do not manufacture a gap.
3. **Stakeholders** — name, role, and slot: buyer / champion / blocker / user / security-gate /
   economic-buyer. Note who was IN the room vs merely mentioned.
4. **Stack & constraints** — systems named, data sources, security/compliance requirements, politics.
5. **Unknowns** — every open question, each tagged HIGH/MED/LOW. A vague answer to a direct question
   is an unknown, not an answer.
6. **Conflicts** — anything that contradicts prior discovery files. Quote both sides; do not silently
   overwrite the old version.

## Step 3 — Write and grade the artifact

Write `discovery-YYYY-MM-DD.md` with the six sections + source type. Update `stakeholders.md` and
`unknowns.md` (merge, never clobber; resolved unknowns get struck through with a date, not deleted).

Then append a **judgment grade** to the artifact — grade YOURSELF 1–5 with one line of evidence each:
- **Customer clarity** — could a stranger state the real problem from this doc alone?
- **Economic relevance** — is there a cost/revenue/risk number, or at least a named lever? (No number
  → grade ≤2 and add "get the number" to unknowns as HIGH.)
- **Evidence quality** — are claims quoted from the source, or inferred? Mark inferences.

## Step 4 — Commit and report

```bash
cd "$OPS" && git add -A && git commit -m "discovery(<name>): <one-line summary>"
```
Report to the user in ≤10 lines: real-vs-stated verdict, new stakeholders, top 3 unknowns, the
judgment grades, and the single most important question to ask next. If anything generalizes beyond
this customer, append one line to `learnings.jsonl`:
`{"ts":"<iso>","skill":"discovery","engagement":"<name>","insight":"..."}`
