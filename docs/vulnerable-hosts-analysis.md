# Vulnerable Hosts, Credentials, and Software Exposure

## Objective

Evaluate the consequences of known operating-system and service weaknesses in an authorized, simulated network, then translate the observations into defensible remediation priorities.

## What my report documents

The *Exploiting Vulnerable Hosts* exercise included three Windows training hosts representing Windows Vista, Windows Server 2012 and Windows Server 2016. My academic write-up recorded system identification, controlled Metasploit/Meterpreter sessions, review of account information, password-hash analysis using John the Ripper, and separate Heartbleed and Shellshock demonstrations.

I am intentionally not reproducing source IP addresses, credentials, account names, exploit steps or raw screenshots.

## Findings and defensive interpretation

### 1. Legacy and vulnerable systems increase exposure

Knowing which operating systems and services are present is essential for prioritizing remediation. A version inventory is not enough by itself; defenders also need exposure, support status, criticality and compensating controls.

**Proposed controls:** trustworthy asset inventory, vulnerability-management cadence, supported versions, service minimization, restricted network pathways and risk-accepted exceptions with owners.

### 2. Credential access can magnify an initial compromise

The exercises illustrated how accounts, credentials and password material can become reachable after host access. The security issue is broader than one weak password: overprivileged service accounts and reused credentials can turn a local event into a wider incident.

**Proposed controls:** MFA where applicable, least privilege, modern credential protections, strong service-account governance, unique local administrator credentials, credential rotation after compromise and identity-event monitoring.

### 3. Known flaws can have different effects

- **Heartbleed:** illustrates unintended disclosure of memory content by a vulnerable service.
- **Shellshock:** illustrates the danger of unintended command interpretation in a vulnerable environment.

The response differs by service and system, but both argue for accurate software inventory, timely security updates, exposure reduction and detection for anomalous service behavior.

## Prioritization example

| Question | Why it matters |
| --- | --- |
| Is the vulnerable service externally reachable? | Exposure can alter urgency and containment options |
| Does the host serve a critical function? | Patching may require coordination and testing |
| Are privileged accounts involved? | Credential compromise can expand impact |
| Can segmentation reduce immediate exposure? | Compensating controls may help while a fix is scheduled |
| What evidence would confirm remediation? | Validation prevents risk from being closed on paper only |

## What this project proves

I practiced observing vulnerabilities in a controlled learning environment and communicating what defenders should prioritize. It does **not** establish that I audited a real organization's infrastructure, completed the optional challenge exercises, or professionally administered these tools.
