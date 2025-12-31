# DET-SSH-Bruteforce-By-IP

## Goal
Detect repeated failed SSH authentication attempts from a single source IP within a short time window.

## Data required
Linux SSH/auth logs.

## Query
(Will be added in `sumo/queries/ssh_bruteforce.txt`)

## Alert logic
(Will be added in `sumo/monitors/`)

## Investigation notes
- Check if the source IP is internal or external
- Check if there is a successful login after failures
- Validate target usernames and affected hosts
