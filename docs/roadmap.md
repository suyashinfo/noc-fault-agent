# Roadmap: demo to carrier pilot

## Phase 1: lab integration (read-only)
- Replace synthetic tools with read-only calls to a lab NMS/EMS (vendor EMS/NMS), KPI store and ServiceNow sandbox.
- Keep the tool input/output shapes so prompts are unchanged.
- Keep data confidentiality: only approved lab data reaches the model.

## Phase 2: real eval set
- Build 50+ eval cases from resolved historical incidents with known root causes and fixes.
- Report RCA accuracy, false-remediation rate and time to diagnosis.
- Gate every prompt/model change on the eval score (regression gate in CI).

## Phase 3: controlled execution
- Connect a real executor for a small allow-list of reversible actions (cell lock/unlock, session steering, config rollback).
- Add automated rollback, idempotency and an audit log outside the app.
- Keep engineer approval for every write.

## Phase 4: scale
- Add an orchestrator (pattern 05) for market-wide investigations across vendors and domains.
- Move from keyword search to semantic retrieval over the knowledge base.
- Integrate with the existing rule-based fault remediation framework: rules handle known patterns, the agent handles the long tail.
