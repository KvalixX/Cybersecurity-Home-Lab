<div align="center">

# 🛡️ Cybersecurity Home Lab — Wazuh SIEM & Linux Security Monitoring

**Practical endpoint security monitoring, log analysis, and File Integrity Monitoring (FIM) using Wazuh SIEM on Ubuntu Linux.**

[![Wazuh](https://img.shields.io/badge/Wazuh%20SIEM-4.14.11-0094D4?style=for-the-badge&logo=wazuh&logoColor=white)](https://wazuh.com/)
[![Ubuntu Server](https://img.shields.io/badge/Ubuntu%20Server-Manager%20%26%20Dashboard-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)](https://ubuntu.com/server)
[![Ubuntu Desktop](https://img.shields.io/badge/Ubuntu%20Desktop-26.04.1%20LTS-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)](https://ubuntu.com/desktop)
[![OpenSSH](https://img.shields.io/badge/OpenSSH-Auth%20Monitoring-2C3E50?style=for-the-badge&logo=openssh&logoColor=white)](https://www.openssh.com/)
[![Linux](https://img.shields.io/badge/Linux-Audit%20%26%20FIM-FCC624?style=for-the-badge&logo=linux&logoColor=black)](https://www.kernel.org/)

[Architecture](#%EF%B8%8F-architecture--environment) •
[Completed Tests](#-completed-security-monitoring-tests) •
[Detection Rules](#-wazuh-detection-rules) •
[Evidence](#-screenshots--evidence) •
[Roadmap](#-future-roadmap) •
[Docs](#-documentation)

</div>

---

## 🎯 Project Overview & Objectives

This home lab demonstrates a complete Linux security monitoring pipeline built with **Wazuh SIEM**. It focuses on collecting, normalizing, and investigating host-based security events in real time.

- **SIEM Deployment:** Build a working Wazuh Manager, Wazuh Dashboard, and Linux Agent pipeline.
- **Authentication Monitoring:** Detect failed and successful SSH logins alongside PAM session lifecycles.
- **Account & Privilege Auditing:** Monitor Linux user/group creation and `sudo` root privilege execution.
- **File Integrity Monitoring (FIM):** Validate real-time detection of file creation, modification, and deletion.
- **Evidence-Driven Documentation:** Record exact commands, observed Wazuh rule IDs, severities, and screenshots.

---

## 🏗️ Architecture & Environment

```mermaid
flowchart LR
    Analyst["Security Analyst"] -->|"HTTPS (https://10.0.2.3)"| Dashboard["Wazuh Dashboard (Ubuntu-Server)"]
    Endpoint["Ubuntu-Desktop (10.0.2.15) - Wazuh Agent 001 (UbuntuUser)"] -->|"Security Events, Auth Logs, FIM"| Manager["Wazuh Manager (Ubuntu-Server - 10.0.2.3)"]
    Manager --> Dashboard
```

| Component | Details |
| :--- | :--- |
| **Wazuh Server Hostname** | `Ubuntu-Server` |
| **Wazuh Server IP** | `10.0.2.3` |
| **Wazuh Dashboard** | `https://10.0.2.3` |
| **Monitored Endpoint** | `Ubuntu-Desktop` (`10.0.2.15`) |
| **Endpoint OS** | Ubuntu 26.04.1 LTS |
| **Wazuh Agent Name / ID** | `UbuntuUser` (`001`) |
| **Wazuh Agent Version** | `4.14.11` |

---

## 🧰 Technologies Used

| Technology | Role in Lab |
| :--- | :--- |
| ![Wazuh](https://img.shields.io/badge/Wazuh%20SIEM-0094D4?style=flat-square&logo=wazuh&logoColor=white) | Security event collection, rule correlation, FIM, and Threat Hunting dashboard |
| ![Ubuntu](https://img.shields.io/badge/Ubuntu%20Server-E95420?style=flat-square&logo=ubuntu&logoColor=white) | Hosts the Wazuh Manager and Wazuh Dashboard (`10.0.2.3`) |
| ![Ubuntu](https://img.shields.io/badge/Ubuntu%20Desktop-E95420?style=flat-square&logo=ubuntu&logoColor=white) | Monitored Linux endpoint running Wazuh Agent `4.14.11` (`10.0.2.15`) |
| ![OpenSSH](https://img.shields.io/badge/OpenSSH-2C3E50?style=flat-square&logo=openssh&logoColor=white) | Remote access service and SSH authentication log source |
| ![Linux](https://img.shields.io/badge/Linux%20Logs%20%26%20PAM-FCC624?style=flat-square&logo=linux&logoColor=black) | `journald`, PAM, user/group management, and `sudo` audit telemetry |

---

## ⚙️ Installation & Configuration Overview

1. **Wazuh SIEM (`Ubuntu-Server`):** Deployed Wazuh Manager and Wazuh Dashboard on `10.0.2.3` and verified core services were active.
2. **Wazuh Agent (`Ubuntu-Desktop`):** Installed Wazuh Agent `4.14.11`, registered the endpoint as `UbuntuUser` (ID `001`), and confirmed **Active** status in the Dashboard.
3. **OpenSSH Server (`Ubuntu-Desktop`):** Installed and enabled `openssh-server` to generate SSH authentication events.
4. **FIM (`syscheck`):** Verified `<syscheck>` in `/var/ossec/etc/ossec.conf` with `realtime="yes"` on `/home/kv4lix/fim-test`.

> 📖 Detailed walkthrough: [docs/wazuh-setup.md](docs/wazuh-setup.md)

---

## 🧪 Completed Security Monitoring Tests

| Stage | Scenario | Key Verification / Result | Guide |
| :---: | :--- | :--- | :--- |
| **A** | **Wazuh Setup & Agent Connection** | Agent `001` (`UbuntuUser`) connected and **Active** in Dashboard | [Setup](docs/wazuh-setup.md) |
| **B** | **SSH Service Configuration** | Installed `openssh-server`; verified `active (running)` | [SSH](docs/ssh-monitoring.md) |
| **C** | **SSH Failed Authentication** | `ssh fakeuser@10.0.2.15` → Detected **Rule `5710`** (Level 5) | [SSH](docs/ssh-monitoring.md) |
| **D** | **SSH Successful Authentication** | `ssh kv4lix@10.0.2.15` → Detected **Rules `5715`, `5501`, `5502`** | [SSH](docs/ssh-monitoring.md) |
| **E** | **Linux User Creation** | `sudo adduser testsecurity` → Detected **Rules `5902`, `5901`, `5904`, `5555`, `5402`** | [Users](docs/linux-user-monitoring.md) |
| **F** | **Sudo Privilege Monitoring** | `sudo -k && sudo whoami` → Detected **Rule `5402`** (Level 3) | [Sudo](docs/sudo-monitoring.md) |
| **G** | **File Integrity Monitoring (FIM)** | Creation (**Rule `554`**, L5), Modification (**Rule `550`**, L7), Deletion (Threat Hunting) | [FIM](docs/file-integrity-monitoring.md) |

---

## 🚨 Wazuh Detection Rules

| Rule ID | Description | Severity | Scenario |
| :---: | :--- | :---: | :--- |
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

## 📸 Screenshots & Evidence

All evidence screenshots are preserved in [`evidence/screenshots/`](evidence/screenshots/).

### Security Monitoring Tests

| Evidence | Description |
| :---: | :--- |
| ![SSH Service Status](evidence/screenshots/ssh-service-status.png) | **OpenSSH Service Status** — `ssh` service running on `Ubuntu-Desktop` |
| ![SSH Failed Login Attempt](evidence/screenshots/ssh-failed-login-attempt.png) | **Failed SSH Login Test** — Controlled attempt with `fakeuser@10.0.2.15` |
| ![Ubuntu SSH Auth Logs](evidence/screenshots/ubuntu-ssh-authentication-logs.png) | **SSH Authentication Logs** — Local `journalctl -u ssh` verification |
| ![Wazuh SSH Failed Login Detection](evidence/screenshots/wazuh-ssh-failed-login-detection.png) | **Wazuh Failed SSH Detection** — Rule `5710` alert in Wazuh |
| ![Wazuh Successful SSH Login](evidence/screenshots/wazuh-successful-ssh-login.png) | **Wazuh Successful SSH Login** — Rules `5715`, `5501`, and `5502` |
| ![Ubuntu Linux User Creation](evidence/screenshots/ubuntu-linux-user-creation.png) | **Linux User Creation** — Creating and verifying `testsecurity` |
| ![Wazuh User Creation Detection](evidence/screenshots/wazuh-user-creation-detection.png) | **Wazuh User Creation Detection** — User, group, PAM, and sudo events |
| ![Wazuh Sudo Privilege Monitoring](evidence/screenshots/wazuh-sudo-privilege-monitoring.png) | **Sudo Privilege Monitoring** — Rule `5402` root execution alert |
| ![Wazuh FIM File Creation](evidence/screenshots/wazuh-file-integrity-monitoring.png) | **FIM File Creation** — Rule `554` alert on `security-test.txt` |
| ![Wazuh FIM File Modification](evidence/screenshots/wazuh-file-modification-detection.png) | **FIM File Modification** — Rule `550` checksum change alert |
| ![Wazuh FIM File Deletion](evidence/screenshots/wazuh-file-deletion-detection.png) | **FIM File Deletion** — Deletion event verified in Threat Hunting → Events |

<details>
<summary><b>🖥️ Setup & Environment Verification Screenshots (9 images)</b></summary>

| Evidence | Description |
| :---: | :--- |
| ![Server System Info](evidence/screenshots/server-system-info.png) | `server-system-info.png` — Ubuntu Server system information |
| ![Server Network](evidence/screenshots/server-network.png) | `server-network.png` — Ubuntu Server network configuration |
| ![Client System Info](evidence/screenshots/client-system-info.png) | `client-system-info.png` — Ubuntu Desktop system information |
| ![Wazuh Services](evidence/screenshots/wazuh-services.png) | `wazuh-services.png` — Wazuh core services status |
| ![Wazuh Manager Status](evidence/screenshots/wazuh-manager-status.png) | `wazuh-manager-status.png` — Wazuh Manager service status |
| ![Agent Configuration](evidence/screenshots/agent-configuration.png) | `agent-configuration.png` — Wazuh Agent configuration |
| ![Wazuh Agent Status](evidence/screenshots/wazuh-agent-status.png) | `wazuh-agent-status.png` — Wazuh Agent service status |
| ![Registered Agents](evidence/screenshots/registered-agents.png) | `registered-agents.png` — Registered agents list |
| ![Wazuh Dashboard Agents](evidence/screenshots/wazuh-dashboard-agents.png) | `wazuh-dashboard-agents.png` — Active agent in Wazuh Dashboard |

</details>

---

## 📊 Project Status

- [x] Wazuh Manager & Dashboard deployed on `Ubuntu-Server` (`10.0.2.3`)
- [x] Wazuh Agent `001` (`UbuntuUser`) connected from `Ubuntu-Desktop` (`10.0.2.15`)
- [x] OpenSSH server installed and authentication logging verified
- [x] Failed & successful SSH authentication detection validated
- [x] Linux user creation & `sudo` privilege escalation monitoring validated
- [x] Real-time File Integrity Monitoring (create, modify, delete) validated

---

## 🗺️ Future Roadmap

> **Note:** The items below are **planned** for upcoming lab stages and are **not yet implemented**.

- [ ] Deploy **Kali Linux** as a controlled security testing machine
- [ ] Integrate **Suricata IDS** for network intrusion detection
- [ ] Implement **network traffic monitoring** across the lab
- [ ] Detect **suspicious network activity** through controlled testing
- [ ] Forward and correlate **Suricata alerts inside Wazuh SIEM**
- [ ] Expand **security detection and investigation scenarios**

---

## 📚 Documentation

- [Architecture Overview](docs/architecture.md)
- [Wazuh Setup & Agent Onboarding](docs/wazuh-setup.md)
- [SSH Monitoring](docs/ssh-monitoring.md)
- [Linux User Creation Monitoring](docs/linux-user-monitoring.md)
- [Sudo Privilege Monitoring](docs/sudo-monitoring.md)
- [File Integrity Monitoring (FIM)](docs/file-integrity-monitoring.md)
