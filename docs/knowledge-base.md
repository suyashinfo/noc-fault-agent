# Knowledge base (learning from closed incidents)

The agent does not train a model. It improves by remembering what happened to past incidents and finding them again.

## What is saved

One document per closed incident in the artifact database, collection `learned`, keyed by the ticket id:

```json
{
  "id": "INC0174033",
  "node": "DAL-PE-02",
  "domains": "IP",
  "alarm": "first 200 characters of the alarm",
  "root_cause": "...",
  "action": "...",
  "outcome": "approved | scheduled | monitored | rejected",
  "text": "root cause. Fix: action. Outcome: outcome",
  "ts": 1734620000000,
  "when": "local date/time string"
}
```

Saved when: an engineer approves (executed or scheduled), a read/monitor action completes, or an engineer rejects the fix. Not saved for noise alarms, failed checks, stopped runs or eval runs.

## How it is used

`search_tickets` searches the sample ticket history plus the knowledge base and returns the top 3 by keyword match, preferring learned incidents on ties. The trace shows `Knowledge base hit: <id> (<outcome>)`. The domain-agent prompt tells the agent to reuse fixes that worked and never re-propose a rejected one.

## Managing it

The Knowledge base panel under the alarm inbox shows the latest incidents with their outcome and a Delete button.

## Access

Default artifact database rules: signed-in viewers can read; only the owner and editors/contributors can write or delete. If the artifact is shared publicly, anyone with the link can read the saved incidents, so keep real carrier data out of public artifacts.

Without the database (plain browser), incidents are kept for the current session only.
