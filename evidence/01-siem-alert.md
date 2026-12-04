# Simulated SIEM Alert

> **Lab Note:** This is simulated evidence created for a SOC portfolio exercise. It does not contain data from a real organization.

## Alert

**Alert Name:** Multiple Failed Logons Followed by Successful RDP Login  
**Severity:** Medium  
**User:** `m.cohen`  
**Host:** `MED-PC-17`  
**Source IP:** `185.73.44.19`

## Authentication Events

| Time | Event ID | Result | Logon Type |
|---|---:|---|---:|
| 09:12:04 | 4625 | Failed | 10 |
| 09:12:11 | 4625 | Failed | 10 |
| 09:12:18 | 4625 | Failed | 10 |
| 09:12:25 | 4625 | Failed | 10 |
| 09:12:33 | 4625 | Failed | 10 |
| 09:13:02 | 4624 | Successful | 10 |

## Initial Analyst Status

**Suspicious — Continue Investigation**

Repeated failed authentication attempts followed by a successful RemoteInteractive (RDP) logon require additional investigation and correlation with user, network, and endpoint activity.
