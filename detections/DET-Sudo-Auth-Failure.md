# DET-Sudo-Auth-Failure

## Goal
Detect repeated sudo authentication failures, which may indicate privilege escalation attempts or user error.

## Data required
Linux auth logs (sudo events).

## Query
(Will be added in `sumo/queries/sudo_failures.txt`)

## Alert logic
(Will be added in `sumo/monitors/`)

## Investigation notes
- Identify user, host, and command attempted
- Look for repeated failures or eventual success
- Validate against expected admin activity
