# Project Architecture

## Deployment Model

The Wazuh server uses an all-in-one (single-node) deployment. The Wazuh Manager, Wazuh Indexer and Wazuh Dashboard run on the same Ubuntu Server virtual machine. A separate Windows endpoint runs the Wazuh Agent.

## Logical Architecture

```mermaid
flowchart TB
    subgraph Server["Ubuntu Server 24.04 LTS - Wazuh All-in-One"]
      M["Wazuh Manager"]
      I["Wazuh Indexer"]
      D["Wazuh Dashboard"]
      M --> I
      I --> D
    end

    subgraph Endpoint["Windows Endpoint"]
      A["Wazuh Agent"]
      E["Windows Event Logs"]
      S["Sysmon / PowerShell Logs"]
      SSH["OpenSSH Logs"]
      FIM["FIM: C:\\SOAR-Test"]
      FW["Windows Firewall"]
      RT["remove-threat.exe"]
      E --> A
      S --> A
      SSH --> A
      FIM --> A
    end

    A <-->|"Agent communication (TCP 1514)"| M
    M -->|"VirusTotal hash reputation lookup"| VT["VirusTotal"]
    M -->|"Active Response instructions"| A
    A --> FW
    A --> RT
```

## Main Data Flow

1. Windows event channels, OpenSSH logs, Sysmon events and FIM events are collected by the Wazuh Agent.
2. The Agent forwards collected events to the Wazuh Manager.
3. The Manager decodes and evaluates events using built-in and custom rules.
4. Alerts are indexed and made available in the Wazuh Dashboard.
5. For configured scenarios, Wazuh Active Response runs the selected response program.
6. VirusTotal integration checks file hashes for the monitored file workflow. A matching alert can trigger the custom file-removal response.

## Network Notes

The lab uses a private network and the Windows Agent communicates with the Wazuh server over TCP port 1514. Actual IP addresses are intentionally not hard-coded in this public architecture document because they can change between networks.

## Network Diagram

![Wazuh SOAR lab network architecture](../Screenshots/Architecture.png)
