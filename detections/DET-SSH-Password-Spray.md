# DET-SSH-Password-Spray

## Goal
Detect a single source IP attempting authentication against many distinct usernames (password spraying).

## Severity
**Medium**

## Data required
Linux SSH/auth logs.

## Query
```sumo
_sourceCategory=lab/auth
"Failed password"
| parse "invalid user * from *" as username, src_ip
| timeslice 5m
| count_distinct(username) by src_ip, _timeslice
| where _count >= 3
```

## Alert logic
(Will be added in `sumo/monitors/`)

## Investigation notes
- Identify the list of attempted usernames
- Check if any attempt succeeded
- Look for the same IP targeting other hosts
