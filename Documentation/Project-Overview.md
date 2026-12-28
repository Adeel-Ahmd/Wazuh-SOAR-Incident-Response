# Project Overview

## Introduction

This project demonstrates a small Security Orchestration, Automation and Response (SOAR) lab built around Wazuh SIEM. It monitors a Windows endpoint, detects selected security events and performs configured response actions.

The lab focuses on three scenarios:

1. SSH brute-force activity against Windows OpenSSH.
2. Repeated failed Windows logons used for the RDP brute-force demonstration.
3. Detection and removal of a malicious test file using File Integrity Monitoring (FIM), VirusTotal and a custom Active Response executable.

## Objectives

- Centralize Windows security events in Wazuh.
- Create custom detection and correlation rules.
- Automate selected firewall response actions.
- Use VirusTotal reputation results as part of file detection.
- Develop and use a custom executable to remove a file identified by the VirusTotal alert.
- Keep execution results available in Active Response logs.

## Lab Components

| Component | Role |
|---|---|
| Ubuntu Server 24.04 LTS | Hosts the Wazuh all-in-one deployment |
| Wazuh Manager | Receives and analyzes agent events |
| Wazuh Indexer | Stores and indexes alerts |
| Wazuh Dashboard | Displays security events and alerts |
| Windows endpoint | Test and monitoring endpoint |
| Wazuh Agent | Collects Windows events and FIM data |
| Sysmon | Provides additional endpoint telemetry |
| Windows OpenSSH | Source of SSH authentication logs |
| VirusTotal integration | Checks file reputation using hashes |
| Windows Firewall / netsh | Performs configured firewall response |
| remove-threat.exe | Custom file-removal Active Response program |

## Scope

This is a learning and demonstration lab, not a production deployment. Testing is performed on systems controlled by the project author. Firewall blocking and file deletion are automated actions and should be validated carefully before being used outside a lab.

## Incident Scenarios

### SSH brute force

A custom decoder extracts the source IP and source port from Windows OpenSSH failed-password messages. Rule 100010 detects an individual failed authentication event. Rule 100200 correlates five matching events within 120 seconds. The configured Active Response uses the Windows netsh executable with a 600-second timeout.

### RDP brute force

The workflow uses Wazuh built-in Rule 60122 for failed Windows logons, followed by custom Rule 100300 and correlation Rule 100400. The correlation threshold is five matching events within 120 seconds. The configured response uses netsh with a 600-second timeout.

### Malicious file

The Windows Agent performs real-time FIM monitoring of the dedicated demonstration directory C:\SOAR-Test. Wazuh's VirusTotal integration checks file hashes. Custom Rule 100700 matches the relevant VirusTotal rules 87104 and 87105. The custom remove-threat.exe program receives the alert and, after the Active Response key-check exchange is continued, verifies the target and attempts to remove the file. It writes execution details to active-responses.log.

## Repository Contents

- `Documentation/`: project explanation, architecture and implementation notes.
- `Detection-Rules/`: custom Wazuh rules, OpenSSH decoder and their documentation.
- `Active-Response/`: response component documentation and the Python source for the custom file-removal executable.
- `Architecture/`: reserved for additional architecture or workflow diagrams; the current network diagram is in `Screenshots/`.
- `Screenshots/`: screenshots used as implementation and testing evidence.
- `Results/`: test cases and observed results.

## Safety and Privacy

Before publishing configuration files, remove API keys, tokens, passwords, personal information and any other secrets. Use placeholder values for credentials. Private lab IP addresses can also be replaced with example addresses if they should not be public.
