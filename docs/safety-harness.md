# Safety harness

The harness wraps every tool call and every action. It is plain code, not a prompt, so the model cannot talk its way around it.

## Controls

| Control | When | Behaviour |
|---|---|---|
| Step limit | Before each tool call | Max 8 tool calls per domain agent; the 9th returns an error telling the agent to answer now |
| Credential block | Before each tool call | Inputs mentioning password, secret, community, token or API key are refused |
| Secret redaction | After each tool call | Fields named like community/password/secret/token are replaced with `[REDACTED by hook]` before the model sees them |
| Read/write permissions | Before execution | `read` actions run without approval; every `write` action waits for an engineer to approve or reject |
| Check gate | Before approval | Only proposals that pass all 5 checker criteria reach the approval card |
| Round limit | Checker loop | Max 3 rounds, then hand-off to Tier-2 with evidence |
| Fan-out cap | Parallel diagnosis | Max 3 parallel domain agents |
| Stop button | Any time | Aborts in-flight model calls and pending approval |
| Eval isolation | Eval runs | Actions are never executed; knowledge base excluded from search |

## Trace

Every step is logged in the on-page trace with a type: `think`, `act`, `observe`, `hook`, `info`, `err`. Hook events are highlighted.

## Known limits (prototype)

- Execution is simulated. A real executor needs its own authorization, idempotency and rollback automation.
- Model output is rendered as text (escaped), never as HTML.
- The approval gate is per run; there is no audit trail outside the knowledge base.
