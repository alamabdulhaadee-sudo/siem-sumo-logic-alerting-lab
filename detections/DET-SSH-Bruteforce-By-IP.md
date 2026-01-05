# DET-SSH-Bruteforce-By-IP

## Goal
Detect repeated failed SSH authentication attempts from a single source IP within a short time window.

## Severity
**Medium**

## Data required
Linux SSH/auth logs.

## Query
```sumo
_sourceCategory=lab/auth
"Failed password"
| parse "from * port *" as src_ip, port
| timeslice 5m
| count by src_ip, _timeslice
| where _count >= 3
```

## Alert logic
(Will be added in `sumo/monitors/`)

## Investigation notes
- Check if the source IP is internal or external
- Check if there is a successful login after failures
- Validate target usernames and affected hosts
