# Wazuh Configuration References

This folder contains **sanitized reference excerpts** from the lab configuration. These are not complete replacement configuration files. Use them to understand the settings and compare them with the local Wazuh configuration.

## Files

- `server-active-response.example.xml` — Active Response mappings for the SSH, RDP, and VirusTotal-related rules.
- `windows-agent-fim.example.xml` — File Integrity Monitoring example for the dedicated test directory.

## Lab configuration notes

- Wazuh Manager, Indexer, and Dashboard run together on one Ubuntu Server VM (single-node / all-in-one lab deployment).
- The Windows endpoint runs the Wazuh Agent.
- The Windows agent collects Windows security and system events, PowerShell Operational events, Sysmon Operational events, and OpenSSH-related logs.
- The dedicated real-time FIM demonstration directory is `C:\\SOAR-Test`.
- VirusTotal integration is configured on the Wazuh manager. **The real API key is intentionally not included in this public repository.**
- The custom `remove-threat.exe` is configured as an Active Response command for rule `100700`.

## Important security notes

1. Never commit a real VirusTotal API key, password, token, private certificate, or other secret.
2. Do not publish private lab IP addresses. They can change between networks.
3. The examples use placeholders and must be checked against the installed Wazuh version before use.
4. Test Active Response in an isolated lab with harmless test files and known test source addresses. An automatic firewall block or file deletion can interrupt access or remove data.
5. The custom file-removal response should only be tested with disposable files. Review its source and execution scope before enabling it on a real endpoint.

These examples document the project; they are not intended to be copied over a working `ossec.conf` without review.
