# Architecture

## Overview

```
                      ┌──────────────────────── browser (app/index.html) ────────────────────────┐
 Alarm ──► Router ──┬─► Domain agent (RAN) ──┐                                                    │
 (inbox or │ quick  ├─► Domain agent (IP)  ──┼─► Merge ─► Checker ◄─► Reviser ─► Approval ─► Close │
  pasted)  │ tier   └─► Domain agent (...) ──┘   default   complex     default    engineer   ITSM  │
           │              ▲  default tier                                                │       │
           │              │ tool calls                                                   ▼       │
           │        Tools (JS functions) ◄── hooks ── synthetic network     Knowledge base (db)  │
           └─► Noise lane: suppress, no agent                                                    │
                      └──────────────────────────────────────────────────────────────────────────┘
```

## Components

| Component | Runs where | Description |
|---|---|---|
| UI (inbox, stages, trace, evals, knowledge base) | Browser | Plain HTML/CSS/JS, no build step, no framework |
| Synthetic network | Browser | Nodes, KPIs, topology, change log, past tickets, regional events |
| Tools | Browser | Six JavaScript functions the model can call |
| Hooks | Browser | Pre-tool credential block, post-tool secret redaction, step limit |
| Router | Claude, quick tier | Domain + severity classification, JSON |
| Domain agent | Claude, default tier, with tools | Think/act/observe loop, returns root cause + action JSON |
| Merge | Claude, default tier | Combines parallel findings into one root cause |
| Checker | Claude, complex tier | Scores the proposal on 5 criteria |
| Reviser | Claude, default tier | Rewrites a failed proposal from the checker's fixes |
| Approval gate | Browser | Engineer approves or rejects every write action |
| Close | Browser (simulated) | Prechecks, execution, KPI re-check, ServiceNow update |
| Knowledge base | Artifact database, collection `learned` | One document per closed incident |
| Rule engine | Browser | Deterministic fallback when Claude is unavailable |

## Where AI is used, and where it isn't

**Calls a live Claude model:** router, domain agents (deciding which tools to call and interpreting results), merge, checker, reviser.

**No AI:** UI, data, tool execution, hooks, approval, execution simulation, ticket update, eval grading, knowledge-base storage, rule-engine fallback.

**No training or fine-tuning.** Each model call is stateless. Learning happens through the knowledge base and evals.

## Runtime dependencies

- Claude artifact runtime: `claude.use("sample")` for model calls and `claude.use("db")` for the knowledge base. Both are optional; the page detects their absence and degrades.
- Google Fonts (Inter, Space Grotesk), with system font fallbacks.
- No other external libraries.

## Data flow for one alarm

1. Alarm text (plus node, severity, time) goes to the router.
2. The router's domains decide the path: Noise → suppress; one domain → one agent; several → parallel agents (capped at 3) + merge.
3. Every tool call goes through the harness: step counter → credential check → tool function → secret redaction → trace log → back to the model. Observations are also collected for the checker.
4. The checker receives the severity, all observations and the proposal. Pass = all 5 criteria true.
5. A passed write action shows an approval card. Read actions run without approval.
6. On approve, reject or monitor, the incident is written to the knowledge base.
