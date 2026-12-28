# Test Results

This page tracks the validation of the three incident-response scenarios. Results remain **pending** until they are confirmed in the lab and supported by screenshots or logs.

| Scenario | Validation step | Expected evidence | Status |
|---|---|---|---|
| SSH brute force | Generate failed OpenSSH authentication events | Rule 100010 alert | Pending evidence |
| SSH brute force | Reach five matching failures within 120 seconds | Rule 100200 threshold alert | Pending evidence |
| SSH response | Verify the configured netsh Active Response | Endpoint firewall/Active Response log evidence | Pending evidence |
| RDP brute force | Generate Windows failed logon events (Event ID 4625) | Built-in rule 60122 and custom rule 100300 | Pending evidence |
| RDP brute force | Reach five matching failures within 120 seconds | Rule 100400 threshold alert | Pending evidence |
| RDP response | Verify the configured netsh Active Response | Endpoint firewall/Active Response log evidence | Pending evidence |
| File monitoring | Create or modify a harmless file in C:\SOAR-Test | FIM event in Wazuh | Pending evidence |
| VirusTotal | Use a safe, authorized test procedure to validate integration | VirusTotal-related alert and custom rule 100700 | Pending evidence |
| File response | Review the custom Active Response execution | Active Response log showing the actual result | Pending evidence |

## Evidence locations

The selected project screenshots are available in the `Screenshots/` folder. See [Screenshots README](../Screenshots/README.md) for descriptions. The table above remains pending until each individual test result is confirmed against the corresponding logs or alert details.

## Test safety and reporting

- Perform tests only on the isolated lab systems you own or are authorized to test.
- Use harmless test files and controlled test accounts.
- Confirm firewall behavior before testing; an automatic block can interrupt connectivity.
- Review the custom file-removal executable before enabling it. Test only with disposable files.
- Never upload API keys, passwords, tokens, or unnecessary private IP/user details.
- Do not change a status to **Passed** until the corresponding alert or response has been observed and captured.

