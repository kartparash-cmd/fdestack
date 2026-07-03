# fdestack

**The forward-deployed engineering workflow, as six Claude Code skills.**

Discovery that separates the stated problem from the real one. Scope with binary success criteria
and a named economic lever. POCs that must design before they code. Ships that must pass an audit.
Retros that feed the next engagement. And graded practice reps against the same rubric real
engagements use.

Git-backed. Judgment-graded. Built from an analysis of 40+ real FDE job descriptions at Palantir,
OpenAI, Anthropic, Databricks, Scale, and the consultancies hiring for the role in 2026.

---

## Why

Forward-deployed engineering is two jobs run in parallel: **technical execution** and **embedded
consulting**. Every serious FDE JD says it — "trusted technical advisor," "communicate with C-suite,"
"own the outcome until it's business-critical." Tooling exists for the first job. The second lives in
lost meeting notes and undocumented judgment calls.

fdestack makes the consulting half work like the engineering half: artifacts in git, gates that
enforce order (no scoping before discovery, no code before a design memo, no ship without an audit),
and a judgment rubric graded on every artifact — so the engagement history *is* the git history, and
your delivery skill has a score that moves.

## The loop

| FDE phase | Skill | Artifact |
|---|---|---|
| Discover | `/discovery` | stated-vs-real problem, stakeholders, unknowns |
| Scope & value | `/scope` | binary success criteria + ROI on a named lever |
| Prototype | `/poc` | design memo (gated) → build → learnings writeback |
| Deploy & prove | `/ship` | production build + audit + eval evidence |
| Own & expand | `/operate` | retro, RAID log, expansion roadmap |
| Practice | `/mock` | graded rep against any real artifact + score history |

## Install

```
/plugin marketplace add kartparash-cmd/fdestack
/plugin install fdestack@fdestack
```

Then create your ops repo (engagement data lives here, NOT in this plugin):

```bash
./init-ops ~/fde-ops
```

## A day with fdestack

```
> /discovery acme <paste call transcript>
  → customers/acme/discovery-2026-07-03.md — stated vs real problem, 2 new stakeholders,
    3 HIGH unknowns. Judgment grade: clarity 4/5, economics 2/5 ("no cost named — ask").

> /scope acme "cut invoice-matching toil"
  → warns: economic lever missing from discovery. Asks the wedge question. Forces binary
    criteria ("match rate ≥95% on the March sample" not "improve matching"). Vague items
    → unknowns.md HIGH.

> /poc acme
  → refuses to write code until design.md exists (architecture, data flow, eval plan).
    Then builds in customers/acme/poc/, writes learnings back to decisions.md.

> /ship acme
  → cleanroom build from scope + design (does not read poc code). Runs an audit
    (praxis if installed), blocks on unresolved criticals, writes audit.md + eval numbers.

> /mock acme scope --as skeptical-cfo
  → role-plays the CFO against your real scope doc, grades you 1-5 on nine dimensions,
    appends to scores.jsonl. `/mock --history` shows the trend.
```

## Design principles

- **The ops repo is the engagement.** `customers/<name>/*.md`, committed like code. Six months
  later you know what was decided and why.
- **Gates, but honest ones.** Order is enforced (discovery → scope → poc → ship). Most gates
  warn-and-log rather than hard-block — until you've closed 3 engagements, the tool assumes the
  workflow needs tuning, not you. Two exceptions are hard by design: `/poc` will not code without a
  design memo, and `/ship` will not complete with unresolved critical audit findings.
- **Judgment is graded, not vibes.** Every artifact gets a mini-rubric (customer clarity, economic
  relevance, evidence quality). `/mock` grades the full nine-dimension delivery rubric. Scores land
  in `scores.jsonl` so improvement is a trend line, not a feeling.
- **Practice = real, minus the customer.** `/mock` only consumes artifacts the other skills
  produced. Practice engagements live in `practice/<scenario>/` with the same schema as
  `customers/<name>/`. No synthetic interview-prep theater.
- **Cross-engagement learning compounds.** Every skill appends to and reads from
  `learnings.jsonl` — the second engagement should be easier than the first.

## Pairs well with

[praxis](https://github.com/kartparash-cmd/praxis) — audits the code your engagements produce and
teaches you until you own it. fdestack grades the *engagement*; praxis grades the *code*. `/ship`
uses praxis as its audit gate when installed.

## License

MIT
