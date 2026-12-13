# SSH Monitoring

## 1. OpenSSH Server Setup

Initially, the SSH service was not installed on `Ubuntu-Desktop` (`10.0.2.15`). OpenSSH Server was installed, enabled, and started:

```bash
sudo apt update
sudo apt install openssh-server -y
sudo systemctl enable --now ssh
```

Verified service status:

```bash
sudo systemctl status ssh
```

Expected and observed state: `active (running)`.

![SSH Service Status](../evidence/screenshots/ssh-service-status.png)

---

## 2. Failed SSH Authentication Detection

### Test Execution

From `Ubuntu-Server`, a controlled failed login attempt was executed using a nonexistent username and an incorrect password:

```bash
ssh fakeuser@10.0.2.15
```

![SSH Failed Login Attempt](../evidence/screenshots/ssh-failed-login-attempt.png)

### Local Log Verification

Checked the SSH service logs on `Ubuntu-Desktop`:

```bash
sudo journalctl -u ssh
```

Observed log events included:
- Invalid user `fakeuser`
- Authentication failure
- Failed password for invalid user
- Connection closed

![Ubuntu SSH Authentication Logs](../evidence/screenshots/ubuntu-ssh-authentication-logs.png)

### Wazuh Detection

Wazuh detected the failed SSH login attempt:

| Field | Value |
|---|---|
| **Rule ID** | `5710` |
| **Description** | `sshd: Attempt to login using a non-existent user` |
| **Severity** | Level 5 |

Additional related PAM/SSH events were also observed.

![Wazuh SSH Failed Login Detection](../evidence/screenshots/wazuh-ssh-failed-login-detection.png)

---

## 3. Successful SSH Authentication Detection

### Test Execution

From `Ubuntu-Server`, a successful SSH login was performed:

```bash
ssh kv4lix@10.0.2.15
```

Session verification commands:

```bash
whoami
hostname
exit
```

### Wazuh Detection

Wazuh recorded the full authentication and session lifecycle:

| Rule ID | Description |
|---|---|
| `5715` | SSH authentication success |
| `5501` | PAM login session opened |
| `5502` | PAM login session closed |

![Wazuh Successful SSH Login](../evidence/screenshots/wazuh-successful-ssh-login.png)
