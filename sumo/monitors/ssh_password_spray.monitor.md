# SSH Password Spray – Monitor

**Type:** Log Monitor  
**Schedule:** Every 10 minutes  
**Time Range:** Last 10 minutes  

## Trigger Condition
Trigger when a **single source IP** attempts authentication against **multiple different usernames** within a short time window.

## Threshold Logic
- Condition: ≥ 3 distinct usernames
- Grouped by: source IP
- Timeslice: 10 minutes

## Severity
Medium

## Notification
- Email notification (simulated)
- Slack notification (simulated)

## Notes
Password spraying attempts are designed to avoid lockouts by using common passwords.
Investigate whether the usernames targeted are valid accounts.
