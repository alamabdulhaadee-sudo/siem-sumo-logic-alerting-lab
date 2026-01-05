# Sudo Authentication Failures – Monitor

**Type:** Log Monitor  
**Schedule:** Every 10 minutes  
**Time Range:** Last 10 minutes  

## Trigger Condition
Trigger when **repeated sudo authentication failures** occur for the same user or host.

## Threshold Logic
- Condition: ≥ 3 failures
- Grouped by: user and host
- Timeslice: 10 minutes

## Severity
Medium

## Notification
- Email notification (simulated)
- Slack notification (simulated)

## Notes
Repeated sudo failures may indicate user error or attempted privilege escalation.
Confirm whether activity aligns with expected administrative behavior.
