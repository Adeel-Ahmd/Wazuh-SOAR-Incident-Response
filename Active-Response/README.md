# Active Response

This folder documents the automated response components used by the lab.

## netsh.exe

The project uses Wazuh's built-in Windows `netsh.exe` Active Response command for the configured SSH and RDP brute-force correlation rules. The configured timeout is 600 seconds (10 minutes).

## remove-threat.exe

The project also uses a custom executable named `remove-threat.exe`, developed from Python source code.

It receives the Wazuh Active Response message through standard input, performs the Active Response `check_keys` exchange, reads the file path from the VirusTotal alert, performs file-type and reparse-point checks, and attempts to remove the file. Execution details are written to the Wazuh Agent Active Response log.

## Repository files

- `remove-threat.py` — Python source used to build the custom executable.
- `Configuration/server-active-response.example.xml` — sanitized server-side Active Response reference.

Do not upload compiled binaries unless you intend to distribute them. Never include API keys, tokens, passwords or other secrets.
