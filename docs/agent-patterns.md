# Agent patterns used

Mapping of Anthropic's eight agent patterns to this agent.

| # | Pattern | Where it lives | Model tier |
|---|---|---|---|
| 01 | Single agent | Each domain agent loops think → call tool → observe with six read-only tools and stops at a final JSON answer or 8 steps. | default |
| 02 | Prompt chaining | The fixed pipeline route → diagnose → check → approve → close. Each stage returns JSON the next one reads; a failed check stops the run. | mixed |
| 03 | Routing | A quick-tier call sorts alarms into RAN, IP, Transport, Core or Noise. Noise takes a cheap lane and never reaches an agent. | quick |
| 04 | Parallelization | Multi-domain alarms run up to 3 domain agents at once, capped, then a merge step separates root cause from symptoms. | default |
| 05 | Orchestrator | Not used. Alarms are scoped enough for fixed domain workers. An orchestrator is the next step for market-wide investigations (see roadmap). | — |
| 06 | Evaluator-optimizer | A complex-tier checker scores each fix on 5 explicit criteria. Failures go back as fixes, up to 3 rounds, then hand-off to a human. | complex |
| 07 | Harness | Credential block before tools, secret redaction after tools, step limit, reads run freely, every write waits for approval. | — |
| 08 | Evals | 7 incidents with known answers; scores routing, root cause, action and check; logs tool calls, rounds and time; charts success by run. | — |
| + | Learning | Closed incidents saved to a database and returned by `search_tickets`. | — |

## Why this combination

- **Routing first** keeps cost low at carrier alarm volumes: noise and simple cases never reach the expensive tiers.
- **Per-domain single agents** keep each prompt and tool set small and focused.
- **Parallel agents only on multi-domain alarms** cut latency where it matters (cluster outages) without paying for it on every alarm.
- **The checker before any action** is the safety layer that makes closed-loop remediation acceptable to an operator.
- **Evals** turn "the demo looked good" into a number a carrier can trust.
