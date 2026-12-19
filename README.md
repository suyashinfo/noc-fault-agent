# NOC Fault Agent

An agentic AI prototype for telecom network operations. It takes a network alarm, routes it to the right domain, diagnoses it with network tools, checks the proposed fix against safety rules, asks an engineer before changing anything, closes the ticket, and learns from every closed incident.

Built on Anthropic's agent design patterns: single agent, prompt chaining, routing, parallelization, evaluator-optimizer, harness, and evals. Runs on synthetic network data for safe demos.

> **Status:** prototype / demo. All network data, change logs, tickets and execution steps are simulated. No live network access.

## Live demo

https://suyashinfo.github.io/noc-fault-agent/

The hosted page runs in rule-engine mode: the full pipeline works on the seven sample scenarios with a deterministic rule engine, and the knowledge base is kept for the session. The badge at the top of the page shows the active mode.

## What it does

```
Alarm ─► 1 Route ─► 2 Diagnose ─► 3 Check ─► 4 Approve ─► 5 Close ─► Knowledge base
```

| Stage | What happens | Pattern |
|---|---|---|
| 1. Route | Classifies the alarm into RAN, IP, Transport, Core or Noise and sets severity P1–P4. Noise is suppressed without spending an agent. | Routing |
| 2. Diagnose | A domain agent loops think → act → observe over six read-only tools, max 8 steps. Multi-domain alarms run up to 3 agents in parallel, then a merge step separates root cause from symptoms. | Single agent, Parallelization |
| 3. Check | A checker scores the fix on 5 explicit criteria. Failures go back as fixes, up to 3 rounds, then hand-off to a human. | Evaluator-optimizer |
| 4. Approve | Read-only actions run on their own. Every write action waits for an engineer. Hooks block credential requests and redact secrets. | Harness |
| 5. Close | Simulated prechecks, execution, KPI re-check and ServiceNow update. The incident is saved to the knowledge base. | Prompt chaining |

An **Evals** tab scores the agent on 7 incidents with known answers and charts success by run.

## Quick start

The app is one self-contained HTML file: `index.html`. Open it in any browser, or serve the folder with any static host.

**Live AI mode:** the live AI path and persistent knowledge base use the Claude artifact runtime (`claude.use("sample")` and `claude.use("db")`). Publish `index.html` as a Claude artifact with capabilities `{ "sample": {}, "db": {} }` for full functionality. Without that runtime the page falls back to the rule engine automatically.

## Repository layout

```
noc-fault-agent/
├── index.html              The complete application (UI, data, tools, pipeline, evals)
├── README.md               This file
├── CHANGELOG.md            Version history
└── docs/
    ├── architecture.md     Pipeline, components, data flow
    ├── agent-patterns.md   How each Anthropic pattern maps to this agent
    ├── tools-and-data.md   Tool definitions and the synthetic network
    ├── prompts.md          Prompts and checker criteria
    ├── safety-harness.md   Hooks, permissions, step limits, approval flow
    ├── evals.md            Eval set and grading rules
    ├── knowledge-base.md   Learning from closed incidents
    └── roadmap.md          Path from demo to a carrier pilot
```

## Key facts

- **AI usage:** router, domain agents, merge step, checker and reviser call Claude through the artifact runtime at three model tiers (quick, default, complex). Everything else runs in the browser.
- **No model training.** Improvement comes from evals and from the knowledge base of closed incidents.
- **No API keys** in the code. Live calls run under the viewer's Claude account.
- **Confidentiality:** alarm text and tool results are sent to the model in live mode. Use synthetic or approved data only.

## Author

Suyash Rai
