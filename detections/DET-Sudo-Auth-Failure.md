# DET-Sudo-Auth-Failure

## Goal
Detect repeated sudo authentication failures, which may indicate privilege escalation attempts or user error.

## Severity
**Medium**

## Data required
Linux auth logs (sudo events).

## Query
```sumo
_sourceCategory=lab/auth
"sudo"
"authentication failure"
```

## Alert logic
(Will be added in `sumo/monitors/`)

## Investigation notes
- Identify user, host, and command attempted
- Look for repeated failures or eventual success
- Validate against expected admin activity
