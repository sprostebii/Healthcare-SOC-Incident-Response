# Healthcare SOC Incident Response

## Overview

This project simulates a SOC Tier 1 investigation of suspicious RDP authentication activity in a healthcare environment.

The goal of the investigation is to analyze authentication and endpoint activity, determine the level of risk, decide whether escalation is required, and recommend appropriate containment actions.

## Scenario

A SIEM alert was triggered after multiple failed authentication attempts were followed by a successful login to a healthcare workstation.

Initial alert data:

- **User:** `m.cohen`
- **Workstation:** `MED-PC-17`
- **Authentication events:** 5 failed logons followed by 1 successful logon
- **Failed logon Event ID:** `4625`
- **Successful logon Event ID:** `4624`
- **Logon Type:** `10`
- **Source IP:** `185.73.44.19`
- **Initial EDR status:** No malware detection

At this stage, the activity was classified as **Suspicious — Continue Investigation** rather than immediately confirmed as malicious.
