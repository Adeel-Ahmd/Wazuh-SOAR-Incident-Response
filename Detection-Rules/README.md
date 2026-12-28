# Detection Rules

This folder contains the custom Wazuh rules and decoder used by the project.

## Custom Rules

| Rule ID | Purpose |
|---|---|
| 100010 | Windows OpenSSH failed-password detection |
| 100200 | SSH brute-force correlation: five matching events within 120 seconds |
| 100300 | RDP-related failed Windows logon detection |
| 100400 | RDP brute-force correlation: five matching events within 120 seconds |
| 100700 | VirusTotal malicious-file alert response trigger |

The custom OpenSSH decoder is named `windows-openssh-failed` and extracts `srcip` and `srcport` from failed-password messages.

## Files

- `local_rules.xml` — custom detection and correlation rules.
- `local_decoder.xml` — custom decoder for Windows OpenSSH failed-password events.

The XML files are provided as project references. Review paths, rule dependencies and Wazuh version compatibility before applying them to another installation.
