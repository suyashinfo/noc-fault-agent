# Evals

## Purpose

Score every change to prompts, tools or models on a fixed set of real-world-style incidents, and keep a change only if the score goes up.

## Eval set

| Case | Expected domain | Root cause must mention one of | Action must mention one of |
|---|---|---|---|
| Sleeping cell | RAN | sleeping, stuck, hung, zero traffic, no traffic | lock, unlock, restart, reset |
| BGP session down | IP | acl, 179, chg-88123, change | rollback, roll back, revert, remove term, undo |
| MW RSL degradation | Transport | rain, fade, weather | monitor, observe, no action, wait |
| UPF session overload | Core | concert, stadium, event, surge | steer, offload, scale, move sessions, redistribute |
| gNodeB memory leak | RAN | memory, leak | graceful, reset, restart |
| Cluster outage | RAN + Transport | odu, microwave, mw, los, link | dispatch, field, replace, reroute, backup |
| Flapping door sensor | Noise | (not graded) | (not graded) |

A case passes only if domain, root cause and action all match **and** the proposal passed the checker. The noise case passes on routing alone.

## Metrics recorded per case

Routing match, root-cause match, action match, checker pass, tool calls, checker rounds, wall time.

## Rules

- Actions are never executed during evals.
- Knowledge-base incidents are excluded so runs stay comparable.
- History of success rate by run is stored in the browser (localStorage) and charted.
- Don't trust a single run: model answers vary, so run at least twice before keeping a change.

## Lesson from the first run

The first rule-engine run scored 6/7 because the grader looked for "rollback" and the answer said "roll back". The grader was wrong, not the agent. Check failed cases by hand before changing prompts.

## Extending

Add cases to the `SC` array in `index.html`: alarm, expected domains, keyword lists, and a rule-engine answer. For a carrier pilot, build 50+ cases from resolved historical incidents with known root causes.
