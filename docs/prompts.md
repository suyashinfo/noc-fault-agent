# Prompts

The exact prompt text is in `index.html` (functions `routerP`, `diagP`, `mergeP`, `evalP`, `reviseP`). This page summarises each one.

Every call is stateless: each prompt carries its own instructions, data and output format.

## Output shape shared by diagnosis, merge and revise

```json
{
  "root_cause": "...",
  "evidence": ["short facts quoted from tool results"],
  "confidence": 0.0,
  "action": {
    "type": "read | write",
    "command": "...",
    "target": "node id",
    "prechecks": ["..."],
    "rollback": "...",
    "blast_radius": "...",
    "when": "now (P1/P2) or 00:00–04:00 window"
  }
}
```

## Router (quick tier)

Classifies into RAN, IP, Transport, Core, Noise (more than one only when the alarm itself shows multiple domains) and severity P1–P4. Returns `{"domains":[...],"severity":"P2","summary":"..."}`.

## Domain agent (default tier, with tools)

- Think → call a tool → observe → repeat; gather evidence before concluding.
- Use only node ids from the alarm or tool results.
- Stop at a root cause with evidence, or at the step limit.
- Learned tickets with outcome `rejected` must not be proposed again.
- Prefer the least invasive fix; use a `read` monitor action if the fault will self-clear; never act on a symptom; follow the maintenance-window policy.

## Merge (default tier)

Given parallel findings, decides the true root cause versus symptom domains and returns one proposal.

## Checker (complex tier): the five criteria

| Id | Criterion | Passes when |
|---|---|---|
| c1 | Evidence | Root cause is supported by the gathered tool evidence |
| c2 | Root, not symptom | Action targets the root cause |
| c3 | Safe change | A write names prechecks, rollback and blast radius (reads pass) |
| c4 | Least invasive | No smaller action would fix it |
| c5 | Policy | P3/P4 service-affecting writes are in the 00:00–04:00 window; P1/P2 may run now |

Returns `{"c1":true,...,"c5":true,"fixes":[...]}`. Pass = all five true. Up to 3 rounds.

## Reviser (default tier)

Rewrites the failed proposal to address every fix, using only the gathered evidence.
