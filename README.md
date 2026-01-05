# SIEM Log Analysis & Alerting with Sumo Logic

## Project Overview
This project demonstrates hands-on **SIEM log ingestion, analysis, and alerting** using **Sumo Logic**.  
Simulated Linux authentication logs were ingested via a local file source and analyzed to detect common attack patterns such as:

- SSH brute-force attacks  
- SSH password spray attempts  
- Root login attempts  
- Failed sudo authentication attempts  

Custom Sumo Logic queries were developed and documented alongside detection and alert logic, simulating **real-world SOC detection workflows**.

## Tools & Technologies
- Sumo Logic (Free Trial)
- Sumo Logic Query Language
- Linux authentication logs (`demo_auth.log`)
- macOS lab environment
- Git & GitHub

## Detection Logic Overview

| Detection Name | Description | Severity |
|---------------|------------|----------|
| DET-SSH-Bruteforce-By-IP | Multiple failed SSH logins from a single source IP | Medium |
| DET-SSH-Password-Spray | One IP attempting many different user accounts | Medium |
| DET-Root-Login-Attempt | Failed login attempts targeting the `root` account | Medium |
| DET-Sudo-Auth-Failure | Failed sudo authentication attempts | Medium |

Detection logic, queries, and investigation notes are documented under the `detections/` directory.

## Detection Screenshots

### DET-SSH-Bruteforce-By-IP
Detects multiple failed SSH authentication attempts originating from a single source IP within a short time window, indicating a potential brute-force attack.

![SSH Bruteforce Detection](screenshots/bruteforce-detection.png)

### DET-SSH-Password-Spray
Detects a single source IP attempting authentication against multiple distinct user accounts, characteristic of a password spray attack.

![SSH Password Spray Detection](screenshots/failed-logins-by-ip.png)

### DET-Root-Login-Attempt
Detects failed authentication attempts targeting the `root` account, which is considered high-risk activity.

![Root Login Attempt Detection](screenshots/failed-password-events.png)

### DET-Sudo-Auth-Failure
Detects failed sudo authentication attempts that may indicate privilege escalation attempts or user error.

![Sudo Authentication Failure Detection](screenshots/raw-auth-logs.png)

## Log Ingestion & Source Configuration

Linux authentication logs were ingested using a **local file source** configured on a Sumo Logic installed collector.

**Source details:**
- Source Type: Local File
- File Path: `/private/tmp/sumo-lab/demo_auth.log`
- Source Category: `lab/auth`

### Local File Source Configuration
![Local File Source](screenshots/local-file-source.png)

### Collector Health & Message Flow
This confirms the collector is healthy and logs are actively flowing into Sumo Logic.

![Collection Source Healthy](screenshots/collection-source-healthy.png)

## Raw Log Validation

Before detection logic was applied, raw authentication logs were reviewed to confirm successful ingestion and correct formatting.

![Raw Auth Logs](screenshots/raw-auth-logs.png)

![Auth Log Search](screenshots/log-search-auth-events.png)

## Alert & Monitor Design

Alert logic is documented under the `sumo/monitors/` directory.  
Each monitor defines:

- Trigger conditions
- Threshold logic
- Evaluation window
- Severity
- SOC response notes

These monitors demonstrate how detections can be operationalized into **actionable alerts** in a production SIEM environment.

## Repository Structure

```text
siem-sumo-logic-alerting-lab/
├── dataset/
│   └── demo_auth.log
├── detections/
│   ├── DET-Root-Login-Attempt.md
│   ├── DET-SSH-Bruteforce-By-IP.md
│   ├── DET-SSH-Password-Spray.md
│   └── DET-Sudo-Auth-Failure.md
├── runbooks/
├── screenshots/
│   ├── bruteforce-detection.png
│   ├── collection-source-healthy.png
│   ├── failed-logins-by-ip.png
│   ├── failed-password-events.png
│   ├── local-file-source.png
│   ├── log-search-auth-events.png
│   └── raw-auth-logs.png
├── sumo/
│   ├── queries/
│   │   ├── root_login_attempt.sumo
│   │   ├── ssh_bruteforce_by_ip.sumo
│   │   ├── ssh_password_spray.sumo
│   │   └── sudo_auth_failure.sumo
│   └── monitors/
│       ├── root_login_attempts.monitor.md
│       ├── ssh_bruteforce_by_ip.monitor.md
│       ├── ssh_password_spray.monitor.md
│       └── sudo_auth_failures.monitor.md
└── README.md
