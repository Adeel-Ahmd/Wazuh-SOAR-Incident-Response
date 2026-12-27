# Test Results

Record the actual outcome of each test after checking the Wazuh Dashboard, endpoint and Active Response logs. Replace the placeholders with observed results; do not mark a test successful without evidence.

| Test | Expected observation | Actual result | Evidence |
|---|---|---|---|
| SSH failed login | Rule 100010 alert | Pending evidence | Add screenshot |
| SSH brute-force threshold | Rule 100200 after five matching events within 120 seconds | Pending evidence | Add screenshot |
| SSH firewall response | Configured netsh response runs | Pending evidence | Add screenshot |
| RDP failed logon | Rule 100300 alert | Pending evidence | Add screenshot |
| RDP brute-force threshold | Rule 100400 after five matching events within 120 seconds | Pending evidence | Add screenshot |
| RDP firewall response | Configured netsh response runs | Pending evidence | Add screenshot |
| FIM test file event | File event for C:\SOAR-Test | Pending evidence | Add screenshot |
| VirusTotal detection | Relevant VirusTotal alert and Rule 100700 | Pending evidence | Add screenshot |
| File removal response | remove-threat.exe result in active-responses.log | Pending evidence | Add screenshot |

## Notes

- Run tests only in the controlled lab.
- Use a harmless test file.
- Redact IPs, usernames and other private details in screenshots where appropriate.
- Do not include API keys or tokens in evidence.
