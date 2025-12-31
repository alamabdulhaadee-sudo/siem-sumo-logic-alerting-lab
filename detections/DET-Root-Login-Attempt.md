# DET-Root-Login-Attempt

## Goal
Detect failed authentication attempts targeting the `root` account.

## Data required
Linux SSH/auth logs.

## Query
(Will be added in `sumo/queries/root_login_attempts.txt`)

## Alert logic
(Will be added in `sumo/monitors/`)

## Investigation notes
- Confirm whether direct root SSH login is permitted
- Identify source IP and target host
- Look for follow-on activity after the attempt
