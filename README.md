# Critical Condition – SOC Investigation & Detection Engineering

## Project Overview

Hands-on SOC investigation and Detection Engineering project based on the **TryHackMe Critical Condition** room.

The scenario simulates a ransomware precursor attack against **Cedar Hollow Health Network (CHHN)**, where the WARD SPIDER eCrime group compromises an internet-facing VPN appliance and progressively moves through the organization's infrastructure.

Using **Splunk Enterprise**, I investigated Windows event logs, reconstructed the attack chain, identified suspicious activity, and improved Sigma detection rules within a simulated Detection-as-Code (DaC) environment.

The objective was to understand why the original detections failed, improve detection coverage, and validate the updated rules before deployment.

## Attack Scenario – WARD SPIDER

The investigation covered the following stages of the intrusion:

1. **Initial Access – VPN Exploitation (T1190):** Compromise of the `VPN-GW01` VPN gateway.
2. **Discovery (T1087, T1018, T1082):** Domain enumeration, privileged account discovery, and identification of backup infrastructure.
3. **Credential Access – DCSync (T1003.006):** Abuse of Active Directory replication permissions through the `svc_netgate` account.
4. **Lateral Movement – SMBExec (T1021.002, T1569.002):** Remote execution against the backup server `BKP-CHHN01`.
5. **Defense Evasion – Inhibit System Recovery (T1490):** Deletion of Shadow Copies and disabling of recovery mechanisms.
6. **Mass Deployment Staging (T1569.002):** Preparation of remote service execution across multiple domain hosts.

The attack was interrupted during the deployment preparation phase, before the ransomware payload was executed.

## Investigation & Technical Activities

### 1. Initial Access – VPN Appliance Investigation

- Investigated Sysmon Process Creation events on `VPN-GW01`.
- Identified suspicious PowerShell execution spawned by `NetGateWorker.exe`.
- Decoded an obfuscated Base64 PowerShell command.
- Identified remote script retrieval using `Net.WebClient` from an external IP address.
- Modified the initial Sigma rule to detect suspicious child processes spawned by the VPN appliance.

### 2. Credential Access – DCSync Investigation

- Analyzed Windows Security Event ID `4662` on `DC-CHHN01`.
- Identified `CHHN\svc_netgate` performing suspicious Active Directory replication operations.
- Investigated the replication permissions associated with the following GUIDs:
  - `1131f6aa-9c07-11d1-f79f-00c04fc2dcd2`
  - `1131f6ad-9c07-11d1-f79f-00c04fc2dcd2`
- Updated the Sigma detection rule to identify suspicious DCSync activity while excluding specified legitimate service accounts.

### 3. Lateral Movement – SMBExec Investigation

- Investigated Windows System Event ID `7045`.
- Identified a suspicious temporary service named `TVXR8F3K` on `BKP-CHHN01`.
- Analyzed the service binary path and command line.
- Identified characteristics consistent with Impacket-style SMBExec execution, including command wrappers, temporary batch files, and administrative share references.
- Developed a Sigma rule to detect suspicious remote service creation.

## Detection Engineering – Detection-as-Code

Reviewed and modified detection rules submitted through pull requests in the simulated TSS Detection-as-Code repository.

| Pull Request | Detection | Result |
|---|---|---|
| PR #1 | VPN Appliance Suspicious Child Process | Updated and validated |
| PR #2 | DCSync Credential Theft | Updated, validated and merged |
| PR #3 | SMBExec Remote Service Execution | Detection rule developed |
| PR #4 | Inhibit System Recovery | Attack technique investigated |
| PR #5 | Mass Deployment Staging | Attack technique investigated |

### Detection Validation Results

**PR #1 – VPN Detection**
- Sigma Syntax Check: Passed
- Converter: Passed
- Environment Validation: 100% score, 3 true positives, 0 false positives
- Automated Red Team Test: 3/3 bypass tests passed
- Total: 4/4 checks passed

**PR #2 – DCSync Detection**
- Sigma Syntax Check: Passed
- Converter: Passed
- Environment Validation: 100% score, 1 true positive, 0 false positives
- Automated Red Team Test: 3/3 bypass tests passed
- Total: 4/4 checks passed
- Pull request successfully merged.

## Tools & Technologies

- **SIEM:** Splunk Enterprise
- **Query Language:** SPL (Search Processing Language)
- **Detection Rules:** Sigma
- **Detection Engineering:** Detection-as-Code (DaC)
- **Log Analysis:** Windows Security Events, Sysmon
- **Attack Framework:** MITRE ATT&CK
- **Investigation Techniques:** Event Correlation, IOC Analysis, Attack Chain Reconstruction
- **Version Control Workflow:** Git-based Pull Requests and Rule Validation

## Screenshots & Evidence

### Splunk – Service Enumeration

![Splunk Service Enumeration](splunk-service-enumeration.png)

### Splunk – SMBExec Service Creation (Event ID 7045)

![SMBExec Service Event](splunk-smbexec-event.png)

### PR #1 – VPN Detection Validation

![PR1 VPN Detection Validation](pr1-vpn-validation.png)

### PR #1 – Sigma Rule Modification

![PR1 Sigma Rule Changes](pr1-sigma-rule.png)

### PR #2 – DCSync Detection Successfully Merged

![PR2 DCSync Detection](pr2-dcsync-merged.png)

## Key Skills Demonstrated

- SOC investigation and incident analysis
- Splunk searches and SPL query development
- Windows Event Log and Sysmon analysis
- Active Directory security monitoring
- MITRE ATT&CK mapping
- Sigma detection rule development and tuning
- Detection validation and false-positive reduction
- Detection-as-Code and Git-based collaboration
- Attack chain reconstruction and threat analysis
