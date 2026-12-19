# Changelog

## v0.2.0 — 2026-12-19
- Knowledge base: closed incidents (approved, scheduled, monitored, rejected) saved to the artifact database.
- `search_tickets` returns learned incidents; agent avoids fixes that engineers rejected.
- Knowledge base panel with delete.
- Evals exclude learned incidents.

## v0.1.0 — 2026-12-19
- Five-stage pipeline: route, diagnose, check, approve, close.
- Six read-only tools over a synthetic DFW/Houston/Austin network.
- Parallel domain agents with merge for multi-domain alarms.
- Five-criterion checker with up to 3 revision rounds.
- Harness: step limit, credential block, secret redaction, write approval.
- Eval set of 7 incidents with success-by-run chart.
- Rule-engine fallback when Claude is unavailable.
- Grader fix: accept "roll back" as well as "rollback".
