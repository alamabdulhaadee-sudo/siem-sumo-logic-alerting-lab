# DET-SSH-Password-Spray

## Goal
Detect a single source IP attempting authentication against many distinct usernames (password spraying).

## Data required
Linux SSH/auth logs.

## Query
(Will be added in `sumo/queries/password_spray.txt`)

## Alert logic
(Will be added in `sumo/monitors/`)

## Investigation notes
- Identify the list of attempted usernames
- Check if any attempt succeeded
- Look for the same IP targeting other hosts
