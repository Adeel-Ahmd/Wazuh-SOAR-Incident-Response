# Screenshots and Evidence

This folder is reserved for genuine screenshots captured from the project lab. No demonstration images have been fabricated.

## Suggested evidence to add

### 1. Wazuh Dashboard
- Dashboard showing the Windows endpoint connected/active.
- Alerts filtered by the custom rule IDs.

### 2. SSH brute-force scenario
- OpenSSH failed-password event.
- Rule 100010 alert.
- Rule 100200 threshold alert.
- Windows firewall/netsh response evidence.

### 3. RDP brute-force scenario
- Windows failed-logon event (Event ID 4625 / built-in rule 60122).
- Rule 100300 alert.
- Rule 100400 threshold alert.
- Windows firewall/netsh response evidence.

### 4. Malicious-file scenario
- FIM event for a harmless test file in `C:\\SOAR-Test`.
- VirusTotal-related alert and Rule 100700.
- Active Response log showing the custom executable's result.

## Before uploading

- Capture screenshots directly from your own lab.
- Hide API keys, tokens, passwords, personal usernames and unnecessary private network details.
- Do not show real malicious files or test against systems you do not own.
- Use clear filenames, for example `ssh-rule-100200.png` or `fim-test-file.png`.
- Update `../Results/Test-Results.md` only after confirming the observed result.

Screenshots are evidence of what happened in the lab; a configuration file alone does not prove that a response executed successfully.
