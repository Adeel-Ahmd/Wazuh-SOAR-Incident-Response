# Implementation Notes

This document describes the implementation based on the project configuration shared for documentation. Do not publish live credentials or API keys.

## 1. Wazuh Server

The server runs Ubuntu Server 24.04 LTS with the Wazuh Manager, Indexer and Dashboard on one virtual machine (all-in-one / single-node).

The Manager receives agent events over TCP port 1514. The Dashboard is used to review alerts and monitor the endpoint.

## 2. Windows Agent

The Windows endpoint runs the Wazuh Agent. The shared configuration includes collection of Windows Application, Security and System events, Sysmon Operational events, PowerShell Operational events, OpenSSH log data and the Active Response log.

The endpoint also has FIM enabled. The dedicated real-time directory used for the malicious-file demonstration is:

`C:\SOAR-Test`

The configuration also contains standard Windows FIM paths and registry monitoring, so C:\SOAR-Test should be described as the dedicated real-time demonstration directory rather than the only monitored path.

## 3. SSH Brute-Force Detection

### Decoder

The custom decoder is named `windows-openssh-failed`. It matches failed-password messages and extracts the source IP and source port:

```xml
<decoder name="windows-openssh-failed">
  <prematch>Failed password for</prematch>
  <regex>from (\S+) port (\d+)</regex>
  <order>srcip, srcport</order>
</decoder>
```

### Rules

- Rule 100010: level 8; detects a failed Windows OpenSSH password authentication event.
- Rule 100200: level 10; correlates five matching events within 120 seconds.

The rules include MITRE ATT&CK references T1110.001 and T1110 respectively.

### Response

The configured response uses Wazuh's Windows `netsh.exe` command to apply a firewall action. The configured timeout is 600 seconds.

## 4. RDP Brute-Force Detection

- Built-in Rule 60122 identifies failed Windows logon events.
- Custom Rule 100300 creates the project-specific RDP failed-logon detection.
- Custom Rule 100400 correlates five matching events within 120 seconds.

The configured Active Response uses the Windows `netsh.exe` command with a 600-second timeout.

## 5. Malicious File Detection

The Windows Agent monitors the dedicated demonstration directory `C:\SOAR-Test` in real time. Wazuh FIM events are processed by the Manager and the VirusTotal integration checks file hashes.

Custom Rule 100700 is configured to match VirusTotal-related rules 87104 and 87105 and raise a level-12 alert.

## 6. Custom Active Response: remove-threat.exe

The deployed response component is `remove-threat.exe`. The source code supplied for this project is Python; the deployed component is the compiled executable, not a PowerShell script.

### Processing sequence

1. Reads the Active Response JSON message from standard input.
2. Parses the message and accepts the `add` command.
3. Extracts the alert rule ID and VirusTotal source file path.
4. Sends those values in a `check_keys` message to the Active Response framework.
5. Waits for the framework's `continue` or `abort` response.
6. If continued, checks whether the target path exists.
7. Rejects NTFS alternate data streams, symbolic links, reparse points and targets that are not regular files.
8. Calls Python's `os.remove()` on the resolved file path.
9. Writes execution details to the Windows Agent Active Response log.

The program logs startup, key-check exchange, removal outcome and completion. It also handles invalid JSON and unexpected command values.

### Important implementation note

The supplied source obtains the file path from the VirusTotal alert. It does not contain an explicit allow-list restricting deletion to `C:\SOAR-Test`. The test directory is the dedicated real-time FIM location for the demonstration; this is separate from a path restriction inside the executable.

## 7. Active Response Configuration Summary

| Response | Trigger | Configured behavior |
|---|---|---|
| netsh | Rule 100200 | Windows firewall response; 600-second timeout |
| netsh | Rule 100400 | Windows firewall response; 600-second timeout in server configuration |
| remove-threat | Rule 100700 | Runs custom file-removal executable |

Always verify the final server-side and agent-side configuration together before making changes. Only publish sanitized configuration excerpts.

## 8. Validation Evidence

The repository's `Screenshots/` folder contains the selected visual evidence:

- `Architecture.png` — lab network architecture.
- `ssh brute force.png` — SSH brute-force alert and Active Response.
- `firewall rule.png` — Windows Firewall blocking rule.
- `rdp brute force.png` — RDP brute-force alert and Active Response.
- `file deletion.png` — EICAR test file, VirusTotal/FIM alert, removal response and post-response folder verification.

See [Screenshots README](../Screenshots/README.md) for the evidence descriptions.

## 9. Security Considerations

- Never commit a VirusTotal API key or any other credential.
- Test automated firewall rules in an isolated environment.
- Use harmless test files and controlled test accounts.
- File deletion is destructive; validate the alert path and response behavior before enabling automation.
