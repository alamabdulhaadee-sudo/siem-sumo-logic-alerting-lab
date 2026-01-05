# DET-Root-Login-Attempt

## Goal
Detect failed authentication attempts targeting the `root` account.

## Severity
**Medium**

## Data required
Linux SSH/auth logs.

## Query
```sumo
_sourceCategory=lab/auth
"Failed password"
"invalid user root"
```

## Alert logic
(Will be added in `sumo/monitors/`)

## Investigation notes
- Confirm whether direct root SSH login is permitted
- Identify source IP and target host
- Look for follow-on activity after the attempt
