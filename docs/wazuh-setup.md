# Wazuh Setup & Agent Onboarding

## Overview

Wazuh SIEM was deployed on `Ubuntu-Server` (`10.0.2.3`), and the Wazuh Agent was installed and registered on `Ubuntu-Desktop` (`10.0.2.15`).

## Server & Agent Summary

- **Wazuh Dashboard**: `https://10.0.2.3`
- **Agent Name**: `UbuntuUser`
- **Agent ID**: `001`
- **Agent Version**: `4.14.11`
- **Agent OS**: Ubuntu 26.04.1 LTS
- **Agent Status**: Active in Wazuh Dashboard

## Verification Steps Completed

1. Installed and started Wazuh Manager and Wazuh Dashboard services on `Ubuntu-Server`.
2. Installed and configured the Wazuh Agent on `Ubuntu-Desktop` to point to `10.0.2.3`.
3. Confirmed agent registration and `Active` status in the Wazuh Dashboard.

## Evidence

- ![Wazuh Services](../evidence/screenshots/wazuh-services.png)
- ![Wazuh Manager Status](../evidence/screenshots/wazuh-manager-status.png)
- ![Agent Configuration](../evidence/screenshots/agent-configuration.png)
- ![Wazuh Agent Status](../evidence/screenshots/wazuh-agent-status.png)
- ![Registered Agents](../evidence/screenshots/registered-agents.png)
- ![Wazuh Dashboard Agents](../evidence/screenshots/wazuh-dashboard-agents.png)
