# Lab Architecture

## Overview

The home lab is built using virtualized Linux systems to simulate an enterprise endpoint-to-SIEM monitoring pipeline. Security telemetry generated on the monitored endpoint (`Ubuntu-Desktop`) is collected by the Wazuh Agent and transmitted to the Wazuh Manager (`Ubuntu-Server`) for rule evaluation and visualization in the Wazuh Dashboard.

## Architecture Diagram

```mermaid
flowchart LR
    Analyst["Security Analyst"] -->|"HTTPS (https://10.0.2.3)"| Dashboard["Wazuh Dashboard (Ubuntu-Server)"]
    Endpoint["Ubuntu-Desktop (10.0.2.15) - Wazuh Agent 001 (UbuntuUser)"] -->|"Security Events, Auth Logs, FIM"| Manager["Wazuh Manager (Ubuntu-Server - 10.0.2.3)"]
    Manager --> Dashboard
```

## Systems Inventory

| Role | Hostname | IP Address | OS / Software |
|---|---|---|---|
| **Wazuh Manager & Dashboard** | `Ubuntu-Server` | `10.0.2.3` | Ubuntu Server, Wazuh Manager, Wazuh Dashboard (`https://10.0.2.3`) |
| **Monitored Endpoint** | `Ubuntu-Desktop` | `10.0.2.15` | Ubuntu 26.04.1 LTS, Wazuh Agent `4.14.11` (`UbuntuUser`, ID `001`), OpenSSH Server |

## Evidence

- ![Server System Info](../evidence/screenshots/server-system-info.png)
- ![Server Network](../evidence/screenshots/server-network.png)
- ![Client System Info](../evidence/screenshots/client-system-info.png)

## Planned Additions

Future lab expansion will introduce:
- A **Kali Linux** machine for controlled security testing.
- **Suricata IDS** for network traffic inspection and alert forwarding into Wazuh.
