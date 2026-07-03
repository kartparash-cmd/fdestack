---
name: mock
description: |
  Graded delivery practice against REAL engagement artifacts. Role-plays a counterparty (skeptical
  CFO, security-minded CISO, impatient CTO, confused end user) against a discovery, scope, design,
  status memo, or demo the other fdestack skills produced — then grades the user 1-5 on a
  nine-dimension delivery rubric and appends to scores.jsonl so skill becomes a trend line.
  "/mock --history" prints the scoreboard.

  Proactively invoke when the user wants to practice presenting/defending an artifact, prep for a
  customer meeting or interview round, or says "grill me on this", "play the CFO", "mock this scope".
  Usage: /mock <name> <artifact> [--as <persona>] | /mock --history
---

# /mock

Reps against your real work — because practice detached from real artifacts is theater.

## Step 0 — Resolve + the realness rule

Resolve ops repo. `--history` → skip to Step 4. Otherwise: first arg = engagement, second = artifact
(`discovery | scope | design | evidence | status | demo`). Load that file from the engagement dir.

**The realness rule:** /mock only consumes artifacts the other skills produced. If the artifact
doesn't exist, say what to run to create it (e.g. "/scope acme first") and stop. No synthetic
scenarios — the fastest way for practice to stop transferring is to detach it from real work.
(Practice engagements under `practice/<scenario>/` count as real — they went through the same skills.)

## Step 1 — Set the table

Pick the persona (default by artifact: scope→skeptical CFO · design→client architect ·
discovery→the actual stakeholder from stakeholders.md · status→impatient buyer · demo→confused
non-technical end user). Announce the format: "I'm <persona>. You have 90 seconds to open. I'll
interrupt like a real one." If the user has a voice-recording tool, remind them to record the session
and speak answers OUT LOUD before typing summaries — the transcript is the rep.

## Step 2 — Run the session (10–20 min)

Role-play honestly: interrupt, push on the weakest number, ask "why should I pay for this",
challenge one technical choice, go quiet once (silence is a test — see if the user fills it by
over-explaining). Stay in character except for a single mid-session nudge if the user leads with
technical mechanism instead of business outcome.

## Step 3 — Break character and grade

Grade 1–5 with one line of evidence each — the nine dimensions:
1. discovery quality (did they ask before asserting?)
2. business-metric clarity
3. listen ratio (estimate; who held the floor?)
4. synthesis (reframed, or just restated?)
5. executive clarity (the point in 90s, no jargon)
6. technical translation
7. tradeoff handling (options named honestly?)
8. meeting control (agenda held under interruption?)
9. next-step close (owner + date, or a vague ending?)

**Hard fails** (any one caps the session grade at 2): no success metric mentioned · led with tech
mechanism · no next step · zero risks surfaced · defensive under challenge.

Append to `$OPS/scores.jsonl`:
`{"ts":"<iso>","engagement":"<name>","artifact":"<type>","persona":"<who>","scores":{...},"hard_fails":[...],"note":"<one line>"}`

Then give exactly: the ONE dimension to drill next, one line the user said that worked (keep it),
and one rewritten line to replace their weakest moment.

## Step 4 — `--history` (the scoreboard)

Read `scores.jsonl`; print: sessions count · average per dimension (last 5 vs first 5 — the trend) ·
hard-fail frequency · weakest dimension → suggested next /mock. If session count with a
`"human":true` flag is <4, remind: rubric targets require reps with real humans too, not only this tool.

## Commit

```bash
cd "$OPS" && git add -A && git commit -m "mock(<name>): <artifact> vs <persona> — <avg>"
```
