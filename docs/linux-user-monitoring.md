# Linux User Creation Monitoring

## Test Execution

A test user account was created on `Ubuntu-Desktop` (`10.0.2.15`):

```bash
sudo adduser testsecurity
```

Verified the new account entry:

```bash
getent passwd testsecurity
```

Observed output:

```text
testsecurity:x:1001:1001:,,,:/home/testsecurity:/bin/bash
```

![Ubuntu Linux User Creation](../evidence/screenshots/ubuntu-linux-user-creation.png)

## Wazuh Detection

Wazuh detected multiple account management and privilege events associated with creating the user:

| Rule ID | Description |
|---|---|
| `5902` | New user added to the system |
| `5901` | New group added to the system |
| `5904` | Information from the user was changed |
| `5555` | PAM user changed password |
| `5402` | Successful sudo to ROOT executed |

![Wazuh User Creation Detection](../evidence/screenshots/wazuh-user-creation-detection.png)
