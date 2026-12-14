# Critical Condition | Detection Engineering with Splunk

## Project Overview

Hands-on Detection Engineering investigation completed through the **TryHackMe Critical Condition** lab.

The project involved investigating a simulated ransomware attack against a healthcare organization using **Splunk Enterprise** and a Detection-as-Code platform.

The objective was to analyze security logs, identify attacker activity, improve Sigma detection rules, and validate detections through automated testing.

## Tools & Technologies

- **SIEM:** Splunk Enterprise
- **Query Language:** SPL
- **Detection Engineering:** Sigma
- **Detection-as-Code:** Rule validation and deployment pipeline
- **Framework:** MITRE ATT&CK
- **Log Analysis:** Windows Security Events and Sysmon

## Investigation & Detection Activities

- Investigated suspicious PowerShell execution originating from a VPN appliance.
- Analyzed Windows Event ID 7045 to identify suspicious service installation and potential lateral movement through SMB.
- Investigated Active Directory replication abuse (DCSync), identifying the suspicious account `svc_netgate`.
- Reviewed and improved Sigma detection rules to identify malicious process execution and credential theft.
- Used automated Red Team tests and environment validation to assess detection effectiveness and reduce false positives.
- Reviewed and merged detection rules after successful pipeline validation.

## Detection Validation Results

| Detection | Validation Result |
|---|---|
| VPN Appliance Suspicious Process | 100% score, 3 TP, 0 FP |
| DCSync Credential Theft | 100% score, 1 TP, 0 FP |
| Automated Red Team Tests | 3/3 bypass tests passed |

## Screenshots & Evidence

### 1. Splunk – Service Enumeration
![Splunk Service Enumeration](images/splunk-service-enumeration.png)

### 2. Splunk – Suspicious Service Installation
![Suspicious Service Installation](images/splunk-suspicious-service.png)

### 3. Pull Request #1 – VPN Detection Rule
![VPN Detection Validation](images/pr1-vpn-detection.png)

### 4. Pull Request #1 – Sigma Rule Changes
![VPN Sigma Rule Changes](images/pr1-sigma-rule.png)

### 5. Pull Request #2 – DCSync Detection
![DCSync Detection Validation](images/pr2-dcsync-detection.png)

## Key Skills Demonstrated

- SIEM investigation and log analysis
- SPL query development
- Windows Event Log analysis
- MITRE ATT&CK mapping
- Sigma detection rule development
- Detection validation and false-positive reduction
- Detection-as-Code workflow and Git-based collaboration
