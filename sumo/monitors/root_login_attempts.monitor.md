# Root Login Attempt – Monitor

**Type:** Log Monitor  
**Schedule:** Every 5 minutes  
**Time Range:** Last 5 minutes  

## Trigger Condition
Trigger when **any failed SSH authentication attempt** targets the `root` account.

## Threshold Logic
- Condition: ≥ 1 event
- Grouped by: source IP and host

## Severity
Medium

## Notification
- Email notification (simulated)
- Slack notification (simulated)

## Notes
Direct root login over SSH is typically disabled.
Any attempt should be reviewed to confirm configuration and rule out malicious activity.
