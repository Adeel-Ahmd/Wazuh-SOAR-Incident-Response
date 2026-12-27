# Detection Rules

This folder is intended for sanitized copies of the project's custom Wazuh rules and decoder.

## Custom Rules

| Rule ID | Purpose |
|---|---|
| 100010 | Windows OpenSSH failed-password detection |
| 100200 | SSH brute-force correlation: five matching events within 120 seconds |
| 100300 | RDP-related failed Windows logon detection |
| 100400 | RDP brute-force correlation: five matching events within 120 seconds |
| 100700 | VirusTotal malicious-file alert response trigger |

The custom OpenSSH decoder is named `windows-openssh-failed` and extracts `srcip` and `srcport` from failed-password messages.

## Files to add

- `local_rules.xml` — sanitized custom rules.
- `local_decoder.xml` — custom OpenSSH decoder, if maintained separately.

Before committing, check XML validity and remove any sensitive data. Keep Wazuh rule IDs and descriptions consistent with the running lab.
