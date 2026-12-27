# Automated Incident Response (SOAR) Using Wazuh SIEM

## Project Overview

This project demonstrates a basic Security Orchestration, Automation and Response (SOAR) workflow using Wazuh SIEM. The main purpose is to detect selected security incidents on a Windows endpoint and automatically perform response actions instead of relying completely on manual investigation.

The project uses Wazuh for log collection, security monitoring, detection rules, file integrity monitoring and Active Response. A separate Windows machine is monitored through the Wazuh Agent.

Three security scenarios are covered:

1. SSH Brute Force Detection and Response
2. RDP Brute Force Detection and Response
3. Malicious File Detection and Removal

## Project Architecture

The lab uses a single-node Wazuh deployment with the main Wazuh components installed on one Ubuntu Server virtual machine.

### Main Components

| Component | Purpose |
|---|---|
| Ubuntu Server 24.04 LTS | Hosts the Wazuh server |
| Wazuh Manager | Receives and analyzes endpoint events |
| Wazuh Indexer | Stores and indexes security alerts |
| Wazuh Dashboard | Provides a graphical interface for monitoring |
| Windows 10/11 Endpoint | Machine used for security testing |
| Wazuh Agent | Collects Windows logs and forwards events |
| Sysmon | Provides additional Windows event information |
| VirusTotal | Checks file hashes for known malicious reputation |
| Windows Firewall | Used for automated IP-blocking actions |

### Architecture Diagram

```text
                 Security Monitoring Lab

             +----------------------------+
             |       Ubuntu Server        |
             |                            |
             |       Wazuh Manager        |
             |       Wazuh Indexer         |
             |       Wazuh Dashboard      |
             +-------------+--------------+
                           |
                    Wazuh Agent
                    Communication
                           |
             +-------------+--------------+
             |                            |
             |       Windows Endpoint     |
             |                            |
             |       Wazuh Agent          |
             |       Sysmon               |
             |       OpenSSH Server       |
             |       Windows Firewall     |
             |                            |
             +----------------------------+
                           |
                    File Hash Lookup
                           |
                    +-------------+
                    | VirusTotal  |
                    +-------------+
```

## 1. SSH Brute Force Detection and Response

The first scenario focuses on detecting repeated failed SSH authentication attempts against the Windows OpenSSH service.

### Detection Workflow

- Windows OpenSSH logs failed authentication attempts.
- The Wazuh Agent collects the OpenSSH log file.
- A custom Wazuh decoder named `windows-openssh-failed` extracts the source IP address and source port.
- Custom Rule `100010` detects failed SSH password attempts.
- Rule `100200` detects five matching failures within 120 seconds.

### Automated Response

When the brute-force detection rule is triggered, Wazuh Active Response executes the built-in Windows `netsh.exe` command.

The response is intended to block the attacking source IP through Windows Firewall. The configured timeout is 600 seconds.

**Screenshot Placeholder:** Insert the Wazuh SSH brute-force alert and the Windows Firewall blocking evidence here.

## 2. RDP Brute Force Detection and Response

The second scenario focuses on repeated failed Remote Desktop authentication attempts.

### Detection Workflow

- Windows Security Event Logs collect failed logon events.
- Wazuh's built-in Rule `60122` identifies failed Windows logon attempts.
- Custom Rule `100300` identifies the failed logon events used in this RDP detection workflow.
- Custom Rule `100400` detects five matching failures within 120 seconds.

### Automated Response

Wazuh Active Response uses the configured Windows `netsh.exe` command to apply a firewall-blocking action against the detected source IP.

The configured response timeout is 600 seconds.

**Screenshot Placeholder:** Insert the RDP brute-force alert and firewall response evidence here.

## 3. Malicious File Detection and Removal

The third scenario demonstrates file monitoring and automated removal of a file identified as malicious.

### File Integrity Monitoring

The Windows Wazuh Agent monitors the dedicated test directory:

`C:\SOAR-Test`

Real-time File Integrity Monitoring (FIM) is enabled for this directory. When a file is created or modified, the agent sends the relevant event to the Wazuh Manager.

### VirusTotal Integration

Wazuh uses its VirusTotal integration to check file hashes against VirusTotal's threat intelligence service.

Custom Rule `100700` is configured to identify relevant VirusTotal alerts associated with Rules `87104` and `87105`.

### Custom Active Response Executable

A custom Active Response program named `remove-threat.exe` is used for this scenario.

The executable was developed using Python and registered in the Wazuh Active Response configuration.

Its main workflow is:

1. Receives the Wazuh alert through standard input as JSON.
2. Extracts the alert information.
3. Sends the rule ID and file path through the Active Response `check_keys` process.
4. Waits for Wazuh's response to continue or abort the action.
5. Reads the detected file path from the VirusTotal alert.
6. Checks whether the file exists.
7. Performs additional checks to reject symbolic links, reparse points, NTFS alternate data streams and non-regular files.
8. Removes the file using Python's `os.remove()` function.
9. Records the execution result in `active-responses.log`.

The executable also records execution status and errors for troubleshooting.

**Screenshot Placeholder:** Insert the FIM alert, VirusTotal detection, successful file-removal log and test-directory evidence here.

## Custom Detection Rules

The project uses the following custom Wazuh rules:

| Rule ID | Description |
|---|---|
| 100010 | Detects failed Windows OpenSSH authentication |
| 100200 | SSH brute-force correlation rule |
| 100300 | Detects failed RDP-related Windows logons |
| 100400 | RDP brute-force correlation rule |
| 100700 | Identifies relevant VirusTotal malicious-file alerts |

The brute-force correlation rules use a threshold of five matching events within 120 seconds.

## Active Response Components

| Component | Purpose |
|---|---|
| `netsh.exe` | Windows Firewall response for brute-force scenarios |
| `remove-threat.exe` | Removes the detected malicious file |
| `active-responses.log` | Records Active Response execution details |

## Technologies Used

- Wazuh SIEM
- Ubuntu Server 24.04 LTS
- Windows 10/11
- Wazuh Agent
- Sysmon
- Windows Event Logs
- Windows OpenSSH
- Windows Firewall
- VirusTotal API Integration
- Python
- XML-based Wazuh Detection Rules
- Wazuh Active Response

## Testing and Validation

The project scenarios are tested in a controlled lab environment.

The main validation points include:

- Generating failed SSH authentication attempts.
- Checking whether the SSH brute-force rule is triggered.
- Verifying the configured firewall response.
- Generating failed RDP logon events.
- Checking the RDP detection and response.
- Creating a test file inside the monitored directory.
- Checking the VirusTotal alert and custom detection rule.
- Verifying the execution of `remove-threat.exe`.
- Checking the Active Response log for the removal result.

**Screenshot Placeholder:** Add relevant testing screenshots and final results here.

## Project Limitations

- The project focuses on three selected incident scenarios rather than covering every type of security incident.
- VirusTotal reputation checks depend on external service availability and API limits.
- Automated firewall actions and file deletion should be tested carefully in a controlled environment.
- The lab uses a single-node Wazuh deployment and is not designed as a production-scale architecture.

## Conclusion

This project helped me understand how SIEM monitoring can be connected with automated incident response. Instead of only generating security alerts, Wazuh can also trigger response actions based on configured detection rules.

The project demonstrates firewall-based response for brute-force attempts and a custom executable for malicious-file removal. It also provided practical experience with Windows event monitoring, File Integrity Monitoring, VirusTotal integration and Wazuh Active Response.

## Author

**Adeel Ahmed**

Cybersecurity Project — Automated Incident Response (SOAR) Using Wazuh SIEM

GitHub: https://github.com/Adeel-Ahmd


