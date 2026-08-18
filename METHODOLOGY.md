# Methodology

Written before any measured task ran, so the rule couldn't be loosened after
seeing results.

## Decision rule

All three must hold for a go verdict:

- **(a) Efficiency** — median files-read drops ≥30% and median tool calls drop
  ≥25% versus baseline.
- **(b) Economics** — savings exceed bootstrap plus ongoing cost within 60 days.
  Cost includes engineering time, not just LLM spend.
- **(c) No regression** — no task ends up slower or qualitatively worse.

## Task set

Ten tasks across five categories:

| # | Category | Task shape |
|---|---|---|
| 01 | Comprehension / navigation | Trace an edit through to every analytics path it invalidates |
| 02 | Comprehension / navigation | Locate where a specific business rule lives |
| 03 | Blast radius | Interface method signature change (exercises interface-edge resolution) |
| 04 | Blast radius | Return-type change on a high-fan-in helper |
| 05 | Bug fix | Real historical bug, units conversion across 2 call sites |
| 06 | Bug fix | Real historical bug, population mismatch in a percentage calc |
| 07 | Feature scaffold | New third-party integration following an existing pattern |
| 08 | Feature scaffold | New API endpoint across the project's 7-file convention |
| 09 | Refactor safety | Pure rename of a high-fan-in method |
| 10 | Refactor safety | Structural split of a service |

Tasks 05 and 06 are re-derived from real commits: revert the fix, re-pose it as
a bug report, score against the actual diff. Directly scoreable rather than
subjective. Tasks 01/02/09/10 use a rubric, since no single correct diff exists.

## Protocol

**Baseline is the real setup** — ad hoc grep/read plus the tooling already in
daily use, not a stripped-down agent. The honest comparison is against what is
actually used today.

Each task runs twice, in fresh sessions with no history carryover:

- **With** — graph server enabled, context directory readable, query scripts
  described in-prompt.
- **Without** — graph server removed, context directory blocked via a deny-list
  permission entry.

Both run non-interactively with JSON output, so token and cost data is captured
programmatically rather than eyeballed.

## Metrics captured per run

- Files read (count and list, from the transcript's tool-call log)
- Total tool calls by type
- Input/output tokens, from the API result's usage block
- Wall-clock time
- Correctness score — diff match against the real fix for 05/06; builds clean
  plus matches the documented pattern for 07/08; rubric otherwise

## Validity notes

Two issues surfaced during execution and are recorded rather than smoothed over:

1. **Subagent transcripts are separate.** A delegated subagent's tool calls
   appear in neither the parent transcript nor the turn count, but its cost rolls
   into the total. Any turn-count comparison must read the subagent transcripts
   too.
2. **Permission denials are invisible.** A denied tool call is indistinguishable
   in a transcript from a tool the agent chose not to use. Check the denial log
   before drawing conclusions about tool selection.

A third limitation has no clean fix: with real git history present, a
sufficiently thorough agent can find an already-fixed bug via `git log` rather
than diagnosing it. That is good agent behaviour but is not a test of diagnostic
capability. Either construct synthetic bugs, or accept git archaeology as a
valid-but-different outcome category.
