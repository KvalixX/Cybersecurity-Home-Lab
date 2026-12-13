# File Integrity Monitoring (FIM)

## Configuration

Verified the Wazuh `syscheck` configuration on `Ubuntu-Desktop` (`10.0.2.15`):

```bash
sudo grep -A 15 '<syscheck>' /var/ossec/etc/ossec.conf
```

Relevant configuration:

```xml
<syscheck>
  <disabled>no</disabled>
  <frequency>43200</frequency>
  <scan_on_start>yes</scan_on_start>

  <directories>/etc,/usr/bin,/usr/sbin</directories>
  <directories>/bin,/sbin,/boot</directories>
  <directories realtime="yes">/home/kv4lix/fim-test</directories>
</syscheck>
```

Monitored test directory: `/home/kv4lix/fim-test`

---

## FIM Tests

### Test 1 — File Creation

Created the test directory and file:

```bash
mkdir -p /home/kv4lix/fim-test
echo "Initial security test" > /home/kv4lix/fim-test/security-test.txt
```

**Wazuh Detection:**
- **Rule ID**: `554`
- **Description**: `File added to the system`
- **Severity**: Level 5

![Wazuh FIM File Creation](../evidence/screenshots/wazuh-file-integrity-monitoring.png)

---

### Test 2 — File Modification

Appended content to the monitored file:

```bash
echo "File content modified for FIM testing" >> /home/kv4lix/fim-test/security-test.txt
```

**Wazuh Detection:**
- **Rule ID**: `550`
- **Description**: `Integrity checksum changed`
- **Severity**: Level 7

![Wazuh FIM File Modification](../evidence/screenshots/wazuh-file-modification-detection.png)

---

### Test 3 — File Deletion

Deleted the monitored file:

```bash
rm /home/kv4lix/fim-test/security-test.txt
```

**Wazuh Detection:**
- Confirmed that Wazuh detected the file deletion event in **Threat Hunting → Events**.

![Wazuh FIM File Deletion](../evidence/screenshots/wazuh-file-deletion-detection.png)
