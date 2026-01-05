# SSH Bruteforce by IP – Monitor

**Type:** Log Monitor  
**Schedule:** Every 5 minutes  
**Time Range:** Last 5 minutes  

## Trigger Condition
Trigger when a **single source IP** generates **3 or more failed SSH login attempts** within a 5-minute window.

## Threshold Logic
- Condition: ≥ 3 failed attempts
- Grouped by: source IP
- Timeslice: 5 minutes

## Severity
Medium

## Notification
- Email notification (simulated)
- Slack notification (simulated)

## Notes
This monitor helps detect brute force attempts originating from a single external source.
Follow-up actions may include IP blocking or increased monitoring.
