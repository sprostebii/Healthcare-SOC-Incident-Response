# Simulated EDR Activity

> **Lab Note:** This is simulated evidence created for a SOC portfolio exercise. It does not contain data from a real organization.

## Endpoint

**Hostname:** `MED-PC-17`  
**User:** `m.cohen`

## Post-Login Activity

| Time | Process | Command Line |
|---|---|---|
| 09:14:21 | `cmd.exe` | `whoami` |
| 09:14:34 | `cmd.exe` | `ipconfig /all` |

## Analyst Observation

The commands are legitimate Windows utilities and are not malicious by themselves.

However, they were executed shortly after an anomalous RDP login from an unusual external source.

In this context, the activity may represent system and network discovery and should be correlated with additional endpoint and authentication telemetry.
