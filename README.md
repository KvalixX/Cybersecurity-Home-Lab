# Cybersecurity Home Lab — Wazuh SIEM & Linux Security Monitoring

A practical cybersecurity monitoring home lab built with **Wazuh SIEM** to collect, analyze, and investigate security events on Linux endpoints. This repository documents the lab architecture, endpoint onboarding, authentication and privilege monitoring, and File Integrity Monitoring (FIM) validation tests.

## Table of Contents

- [Project Objectives](#project-objectives)
- [Architecture and Environment](#architecture-and-environment)
- [Technologies Used](#technologies-used)
- [Installation and Configuration Overview](#installation-and-configuration-overview)
- [Completed Security Monitoring Tests](#completed-security-monitoring-tests)
- [Wazuh Detection Rules](#wazuh-detection-rules)
- [Screenshots and Evidence](#screenshots-and-evidence)
- [Project Status](#project-status)
- [Future Improvements](#future-improvements)
- [Documentation](#documentation)

---

## Project Objectives

- Build a functional SIEM monitoring environment using Wazuh Manager, Wazuh Dashboard, and a Linux Wazuh Agent.
- Collect and analyze Linux authentication, privilege escalation, account management, and file integrity logs.
- Validate detection coverage through controlled, repeatable security tests.
- Document observed Wazuh rule IDs, severities, and supporting evidence for each scenario.

---

## Architecture and Environment

The lab consists of two virtualized Linux machines on an isolated lab network:

```mermaid
flowchart LR
    Analyst["Security Analyst"] -->|"HTTPS (https://10.0.2.3)"| Dashboard["Wazuh Dashboard (Ubuntu-Server)"]
    Endpoint["Ubuntu-Desktop (10.0.2.15) - Wazuh Agent 001 (UbuntuUser)"] -->|"Security Events, Auth Logs, FIM"| Manager["Wazuh Manager (Ubuntu-Server - 10.0.2.3)"]
    Manager --> Dashboard
```

### Environment Details

| Component | Details |
|---|---|
| **Wazuh Server Hostname** | `Ubuntu-Server` |
| **Wazuh Server IP** | `10.0.2.3` |
| **Wazuh Dashboard URL** | `https://10.0.2.3` |
| **Monitored Endpoint Hostname** | `Ubuntu-Desktop` |
| **Monitored Endpoint IP** | `10.0.2.15` |
| **Monitored Endpoint OS** | Ubuntu 26.04.1 LTS |
| **Wazuh Agent Name** | `UbuntuUser` |
| **Wazuh Agent ID** | `001` |
| **Wazuh Agent Version** | `4.14.11` |

For detailed network and component notes, see [docs/architecture.md](docs/architecture.md).

---

## Technologies Used

- **Ubuntu Server** — Hosts the Wazuh Manager and Wazuh Dashboard.
- **Ubuntu Desktop** — Monitored Linux endpoint running the Wazuh Agent.
- **Wazuh SIEM** — Security event collection, log analysis, rule matching, and dashboard visualization.
- **OpenSSH** — Remote access service and SSH authentication log source.
- **Linux Audit & System Logs** — `journald`, PAM, and system authentication/account logs.
- **File Integrity Monitoring (FIM)** — Wazuh `syscheck` module for real-time file creation, modification, and deletion monitoring.

---

## Installation and Configuration Overview

1. **Wazuh SIEM Deployment (`Ubuntu-Server`)**: Installed and configured Wazuh Manager and Wazuh Dashboard on `10.0.2.3`, and verified core services were running.
2. **Wazuh Agent Onboarding (`Ubuntu-Desktop`)**: Installed Wazuh Agent `4.14.11`, registered the endpoint as `UbuntuUser` (ID `001`), and confirmed `Active` status in the Wazuh Dashboard.
3. **OpenSSH Server Setup (`Ubuntu-Desktop`)**: Installed and enabled `openssh-server` so SSH authentication events could be generated and monitored.
4. **FIM Configuration (`Ubuntu-Desktop`)**: Verified `<syscheck>` in `/var/ossec/etc/ossec.conf` with real-time monitoring enabled for `/home/kv4lix/fim-test`.

See [docs/wazuh-setup.md](docs/wazuh-setup.md) for setup details and verification commands.

---

## Completed Security Monitoring Tests

### A. Wazuh Installation and Agent Connection
- Deployed Wazuh SIEM on `Ubuntu-Server` (`10.0.2.3`).
- Configured Wazuh Agent `001` (`UbuntuUser`) on `Ubuntu-Desktop` (`10.0.2.15`).
- Verified the agent appears as **Active** in the Wazuh Dashboard.

### B. SSH Service Configuration
OpenSSH Server was not initially installed on `Ubuntu-Desktop`. It was installed, enabled, and verified:

```bash
sudo apt update
sudo apt install openssh-server -y
sudo systemctl enable --now ssh
sudo systemctl status ssh
```

Confirmed service state: `active (running)`.

### C. SSH Failed Authentication Detection
Performed a controlled failed SSH login attempt from `Ubuntu-Server` using a nonexistent username and incorrect password:

```bash
ssh fakeuser@10.0.2.15
```

Verified local SSH logs on `Ubuntu-Desktop` with `sudo journalctl -u ssh`, observing invalid user `fakeuser`, authentication failure, failed password, and connection closed entries. Wazuh detected the attempt with **Rule `5710`** (Level 5) along with related PAM/SSH events. See [docs/ssh-monitoring.md](docs/ssh-monitoring.md).

### D. SSH Successful Authentication Detection
Performed a successful SSH login from `Ubuntu-Server`:

```bash
ssh kv4lix@10.0.2.15
```

Verified the session (`whoami`, `hostname`, `exit`). Wazuh detected **Rule `5715`** (SSH authentication success), **Rule `5501`** (PAM login session opened), and **Rule `5502`** (PAM login session closed). See [docs/ssh-monitoring.md](docs/ssh-monitoring.md).

### E. Linux User Creation Monitoring
Created and verified a test user account on `Ubuntu-Desktop`:

```bash
sudo adduser testsecurity
getent passwd testsecurity
```

Observed output:

```text
testsecurity:x:1001:1001:,,,:/home/testsecurity:/bin/bash
```

Wazuh detected **Rule `5902`** (new user), **Rule `5901`** (new group), **Rule `5904`** (user information changed), **Rule `5555`** (PAM password change), and **Rule `5402`** (sudo to root). See [docs/linux-user-monitoring.md](docs/linux-user-monitoring.md).

### F. Sudo Privilege Monitoring
Cleared cached sudo credentials and executed a privileged command on `Ubuntu-Desktop`:

```bash
sudo -k
sudo whoami
```

Output: `root`. Wazuh detected **Rule `5402`** (`Successful sudo to ROOT executed`, Level 3). See [docs/sudo-monitoring.md](docs/sudo-monitoring.md).

### G. File Integrity Monitoring (FIM)
Verified `<syscheck>` configuration in `/var/ossec/etc/ossec.conf` with real-time monitoring on `/home/kv4lix/fim-test` and tested three file lifecycle events on `/home/kv4lix/fim-test/security-test.txt`:

1. **File Creation**: Detected by Wazuh (**Rule `554`**, Level 5 — *File added to the system*).
2. **File Modification**: Detected by Wazuh (**Rule `550`**, Level 7 — *Integrity checksum changed*).
3. **File Deletion**: Confirmed that Wazuh detected the deletion event in **Threat Hunting → Events**.

See [docs/file-integrity-monitoring.md](docs/file-integrity-monitoring.md) for the full configuration and test steps.

---

## Wazuh Detection Rules

| Rule ID | Description | Severity | Scenario |
|---|---|---|---|
| `5710` | `sshd: Attempt to login using a non-existent user` | Level 5 | Failed SSH login |
| `5715` | SSH authentication success | — | Successful SSH login |
| `5501` | PAM login session opened | — | Successful SSH login |
| `5502` | PAM login session closed | — | Successful SSH login |
| `5902` | New user added to the system | — | Linux user creation |
| `5901` | New group added to the system | — | Linux user creation |
| `5904` | Information from the user was changed | — | Linux user creation |
| `5555` | PAM user changed password | — | Linux user creation |
| `5402` | `Successful sudo to ROOT executed` | Level 3 | User creation / Sudo monitoring |
| `554` | `File added to the system` | Level 5 | FIM file creation |
| `550` | `Integrity checksum changed` | Level 7 | FIM file modification |

---

## Screenshots and Evidence

All captured screenshots are stored in [`evidence/screenshots/`](evidence/screenshots/).

### Setup and Environment Verification

| Screenshot | Description |
|---|---|
| ![Server System Info](evidence/screenshots/server-system-info.png) | `server-system-info.png` — Ubuntu Server system information |
| ![Server Network](evidence/screenshots/server-network.png) | `server-network.png` — Ubuntu Server network configuration |
| ![Client System Info](evidence/screenshots/client-system-info.png) | `client-system-info.png` — Ubuntu Desktop system information |
| ![Wazuh Services](evidence/screenshots/wazuh-services.png) | `wazuh-services.png` — Wazuh core services status |
| ![Wazuh Manager Status](evidence/screenshots/wazuh-manager-status.png) | `wazuh-manager-status.png` — Wazuh Manager service status |
| ![Agent Configuration](evidence/screenshots/agent-configuration.png) | `agent-configuration.png` — Wazuh Agent configuration |
| ![Wazuh Agent Status](evidence/screenshots/wazuh-agent-status.png) | `wazuh-agent-status.png` — Wazuh Agent service status |
| ![Registered Agents](evidence/screenshots/registered-agents.png) | `registered-agents.png` — Registered agents list |
| ![Wazuh Dashboard Agents](evidence/screenshots/wazuh-dashboard-agents.png) | `wazuh-dashboard-agents.png` — Active agent in Wazuh Dashboard |

### Security Monitoring Tests

| Screenshot | Description |
|---|---|
| ![SSH Service Status](evidence/screenshots/ssh-service-status.png) | `ssh-service-status.png` — OpenSSH service running on Ubuntu Desktop |
| ![SSH Failed Login Attempt](evidence/screenshots/ssh-failed-login-attempt.png) | `ssh-failed-login-attempt.png` — Controlled failed SSH login test |
| ![Ubuntu SSH Auth Logs](evidence/screenshots/ubuntu-ssh-authentication-logs.png) | `ubuntu-ssh-authentication-logs.png` — SSH authentication logs via `journalctl` |
| ![Wazuh SSH Failed Login Detection](evidence/screenshots/wazuh-ssh-failed-login-detection.png) | `wazuh-ssh-failed-login-detection.png` — Wazuh Rule `5710` failed SSH detection |
| ![Wazuh Successful SSH Login](evidence/screenshots/wazuh-successful-ssh-login.png) | `wazuh-successful-ssh-login.png` — Wazuh successful SSH login & PAM session events |
| ![Ubuntu Linux User Creation](evidence/screenshots/ubuntu-linux-user-creation.png) | `ubuntu-linux-user-creation.png` — Test user `testsecurity` creation on Ubuntu Desktop |
| ![Wazuh User Creation Detection](evidence/screenshots/wazuh-user-creation-detection.png) | `wazuh-user-creation-detection.png` — Wazuh user/group creation detection |
| ![Wazuh Sudo Privilege Monitoring](evidence/screenshots/wazuh-sudo-privilege-monitoring.png) | `wazuh-sudo-privilege-monitoring.png` — Wazuh Rule `5402` sudo privilege monitoring |
| ![Wazuh FIM File Creation](evidence/screenshots/wazuh-file-integrity-monitoring.png) | `wazuh-file-integrity-monitoring.png` — Wazuh Rule `554` FIM file creation detection |
| ![Wazuh FIM File Modification](evidence/screenshots/wazuh-file-modification-detection.png) | `wazuh-file-modification-detection.png` — Wazuh Rule `550` FIM file modification detection |
| ![Wazuh FIM File Deletion](evidence/screenshots/wazuh-file-deletion-detection.png) | `wazuh-file-deletion-detection.png` — Wazuh FIM file deletion detection in Threat Hunting |

---

## Project Status

**Completed:**
- Wazuh Manager and Dashboard setup on `Ubuntu-Server` (`10.0.2.3`)
- Wazuh Agent `001` (`UbuntuUser`) onboarding on `Ubuntu-Desktop` (`10.0.2.15`)
- OpenSSH server installation and logging verification
- Failed and successful SSH authentication detection
- Linux user creation and account management monitoring
- Sudo privilege escalation monitoring
- Real-time File Integrity Monitoring (creation, modification, deletion)

---

## Future Improvements

The following items are **planned** for future lab stages and are not yet implemented:

- Deploy **Kali Linux** as a controlled security testing machine.
- Integrate **Suricata IDS** for network intrusion detection.
- Implement **network traffic monitoring** across the lab environment.
- Detect **suspicious network activity** through controlled testing.
- Forward and correlate **Suricata alerts within Wazuh SIEM**.
- Expand **security detection and investigation scenarios**.

---

## Documentation

- [Architecture Overview](docs/architecture.md)
- [Wazuh Setup & Agent Onboarding](docs/wazuh-setup.md)
- [SSH Monitoring](docs/ssh-monitoring.md)
- [Linux User Creation Monitoring](docs/linux-user-monitoring.md)
- [Sudo Privilege Monitoring](docs/sudo-monitoring.md)
- [File Integrity Monitoring (FIM)](docs/file-integrity-monitoring.md)
