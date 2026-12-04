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
## Initial Triage

The initial alert showed five failed authentication attempts (Event ID 4625) followed by a successful authentication (Event ID 4624).

This pattern was considered suspicious because repeated failed authentication attempts followed by a successful login may indicate either legitimate user error or an attempt to gain unauthorized access.

The successful authentication used **Logon Type 10 (RemoteInteractive)**, indicating an RDP session.

At this stage, there was not enough evidence to confirm malicious activity.

### Initial Analyst Decision

**Status:** Suspicious — Continue Investigation

The following checks were identified as the next investigation steps:

- Verify whether the activity occurred during the user's normal working hours.
  ## Investigation Findings

Further investigation provided additional context about the authentication activity.

### User Context

- **User:** `m.cohen`
- **Department:** Radiology
- **Normal working hours:** 07:00–16:00
- **Successful RDP login:** 09:13

The login occurred during the user's normal working hours. Therefore, the login time alone was not considered suspicious.

### Source IP Analysis

The source IP `185.73.44.19` was investigated.

Findings:

- **Geolocation:** Netherlands
- **Corporate/VPN IP:** No
- **Previous login activity for the user:** Israel only
- **Known malicious reputation:** None identified

Although the IP address had no known malicious reputation, the source was unusual for this user and was not associated with the organization's corporate VPN infrastructure.

### Post-Login Endpoint Activity

Shortly after the successful RDP session, the following commands were observed on `MED-PC-17`:

| Time | Process | Command |
|---|---|---|
| 09:14:21 | `cmd.exe` | `whoami` |
| 09:14:34 | `cmd.exe` | `ipconfig /all` |

`whoami` can be used to identify the current user and security context.

`ipconfig /all` can be used to enumerate detailed network configuration, including IP addressing, network interfaces, DNS servers, and gateway information.

Both commands are legitimate Windows utilities. However, their execution immediately after an anomalous RDP login was considered suspicious and consistent with possible system and network discovery activity.
- Investigate the source IP address and determine whether it belongs to the corporate network or VPN infrastructure.
- Compare the source location with the user's previous login activity.
- Review additional authentication events around the same timeframe.
- Review EDR telemetry and process activity following the successful RDP session.
- Determine whether the user can confirm the remote login.
## Incident Timeline

| Time | Event | Observation |
|---|---|---|
| 09:12:04 | Event ID 4625 | Failed RDP authentication |
| 09:12:11 | Event ID 4625 | Failed RDP authentication |
| 09:12:18 | Event ID 4625 | Failed RDP authentication |
| 09:12:25 | Event ID 4625 | Failed RDP authentication |
| 09:12:33 | Event ID 4625 | Failed RDP authentication |
| 09:13:02 | Event ID 4624 | Successful RDP authentication |
| 09:14:21 | `cmd.exe` | `whoami` executed |
| 09:14:34 | `cmd.exe` | `ipconfig /all` executed |

## Analyst Assessment

The investigation identified a combination of suspicious indicators:

- Multiple failed RDP authentication attempts were followed by a successful login.
- The successful login originated from an IP address geolocated in the Netherlands.
- The source IP was not associated with the corporate VPN infrastructure.
- Previous login activity for the user had only been observed from Israel.
- System and network discovery commands were executed shortly after the successful RDP session.

The foreign IP address did not have a known malicious reputation, and the login occurred during the employee's normal working hours. These factors were considered during the investigation but were not sufficient to explain the anomalous activity.

## Escalation Decision

**Decision: Escalate to SOC Tier 2 / Incident Response**

The incident should be escalated because the correlation between the anomalous RDP authentication and immediate post-login discovery activity increases the likelihood of unauthorized access.

At this stage, the activity should be treated as a **potential account compromise**.

The available evidence is not sufficient to state with certainty that the account has been compromised. Additional investigation and user verification are required.
## Containment Recommendations

While the incident is being investigated, temporary containment measures should be considered to reduce the risk of further unauthorized activity.

### Recommended Actions

1. **Temporarily restrict the `m.cohen` account**
   - Prevent additional remote authentication until the user's identity and activity are verified.
   - Contact the employee through a trusted communication channel to confirm whether the RDP session was legitimate.

2. **Block the suspicious source IP**
   - Block `185.73.44.19` from connecting to the organization's remote access infrastructure while the investigation is ongoing.

3. **Isolate the affected workstation**
   - Isolate `MED-PC-17` from the network using EDR capabilities.
   - Preserve endpoint visibility so that further process and activity analysis can continue.

4. **Preserve investigation evidence**
   - Retain relevant Windows Event Logs, SIEM alerts, authentication records, and EDR telemetry.
   - Preserve the incident timeline for further investigation by SOC Tier 2 / Incident Response.

5. **Investigate for additional activity**
   - Search for other authentication attempts from the same source IP.
   - Check whether the `m.cohen` account authenticated to other systems.
   - Review endpoint activity for additional discovery, credential access, persistence, or lateral movement indicators.

## Containment Rationale

The goal of containment is to limit potential attacker access without destroying evidence required for further investigation.

Because account compromise has not yet been confirmed, these actions should be coordinated with SOC Tier 2 / Incident Response and performed according to the organization's incident response procedures.
## Healthcare SOC Heightened-Alert Playbook

This playbook provides a basic SOC Tier 1 workflow for investigating suspicious remote authentication activity during a heightened cyber threat period.

### Key Log Sources

| Log Source | What to Review |
|---|---|
| Windows Security Logs | Event IDs 4624 and 4625, logon type, account, workstation, source address |
| SIEM | Correlated authentication alerts, historical activity, related events |
| EDR | Process tree, command-line activity, endpoint behavior |
| VPN / Remote Access Logs | Source IP, user, authentication history, remote access activity |
| Firewall / Network Logs | Connections to and from the affected endpoint |

### Tier 1 Investigation Workflow

1. **Review the authentication pattern**
   - Compare failed and successful logons.
   - Identify the account, workstation, source IP, and Logon Type.

2. **Establish user context**
   - Compare the event with normal working hours.
   - Review previous login locations and authentication history.
   - Determine whether the source is associated with approved VPN or corporate infrastructure.

3. **Review endpoint activity**
   - Examine the EDR process tree after the successful login.
   - Review command-line activity.
   - Look for discovery, credential access, persistence, or lateral movement indicators.

4. **Determine scope**
   - Search for additional authentication attempts from the same source IP.
   - Determine whether the affected account accessed other systems.
   - Check whether similar activity occurred on other endpoints.

5. **Validate and escalate**
   - Contact the user through a trusted channel when appropriate.
   - Correlate authentication, endpoint, and network evidence.
   - Escalate when multiple indicators suggest possible unauthorized access.

### Escalation Criteria

Escalation should be considered when one or more high-risk indicators or multiple correlated suspicious indicators are present, such as:

- Successful remote authentication after repeated failures.
- Authentication from an unusual or unexpected location.
- Source IP not associated with approved corporate remote access infrastructure.
- User denies initiating the session.
- Suspicious post-login process or command-line activity.
- Evidence of credential access, persistence, or lateral movement.
- Similar activity affecting additional accounts or endpoints.

### Containment Considerations

Depending on organizational procedures and analyst permissions:

- Restrict or disable the affected account.
- Block suspicious remote access sources.
- Isolate the affected endpoint through EDR.
- Revoke active sessions or authentication tokens when appropriate.
- Preserve logs and endpoint telemetry.
- Continue investigation to determine the full scope of the incident.
## Conclusion

This investigation began with multiple failed authentication attempts followed by a successful RDP login.

The authentication pattern alone was not sufficient to confirm malicious activity. Additional context showed that the successful session originated from an unusual foreign IP address that was not associated with the corporate VPN infrastructure.

Post-login endpoint activity included system and network discovery commands, increasing the level of suspicion.

Based on the correlation of authentication, network, and endpoint evidence, the incident was escalated as a **potential account compromise**.

The investigation demonstrates the importance of correlating multiple data sources rather than making a decision based on a single alert or indicator.

## Skills Demonstrated

- Windows Security Event Log analysis
- Event ID 4624 and 4625 investigation
- RDP / Logon Type 10 analysis
- SIEM alert triage
- EDR telemetry analysis
- Process and command-line investigation
- IP and authentication context analysis
- Incident timeline reconstruction
- Scope investigation
- SOC Tier 1 escalation decision-making
- Incident containment planning
- SOC playbook development

## What I Learned

This exercise reinforced several important SOC investigation principles:

- Multiple failed logons followed by a successful login are suspicious, but do not automatically confirm an attack.
- Logon Type 10 indicates a RemoteInteractive session and provides important context when investigating RDP activity.
- An IP address does not need to have a known malicious reputation to be relevant to an investigation.
- Legitimate Windows commands such as `whoami` and `ipconfig /all` can become suspicious when analyzed in the context of surrounding activity.
- Authentication, endpoint, network, and user context should be correlated before making an escalation decision.
- A Tier 1 analyst should distinguish between evidence, suspicion, and confirmed compromise.
- Containment actions should follow organizational procedures and preserve evidence for further investigation.

## Final Incident Classification

**Status:** Escalated  
**Classification:** Potential Account Compromise  
**Confirmed Compromise:** No — further investigation required
