# Sudo Privilege Monitoring

## Test Execution

Cached `sudo` credentials were cleared and a privileged command was executed on `Ubuntu-Desktop` (`10.0.2.15`):

```bash
sudo -k
sudo whoami
```

Observed output:

```text
root
```

## Wazuh Detection

Wazuh detected the privileged `sudo` execution:

| Field | Value |
|---|---|
| **Rule ID** | `5402` |
| **Description** | `Successful sudo to ROOT executed` |
| **Severity** | Level 3 |

![Wazuh Sudo Privilege Monitoring](../evidence/screenshots/wazuh-sudo-privilege-monitoring.png)
