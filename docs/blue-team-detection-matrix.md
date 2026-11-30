# Blue-Team Detection and Response Matrix

**Status:** Proposed defensive design derived from the ISSC 262 lab observations. No SIEM rules or production alert pipelines were deployed as part of this document.

| Lab-observed behavior or risk | Data a defender could collect | First triage question | Containment / remediation concept |
| --- | --- | --- | --- |
| Host/service enumeration | Firewall flow records, network sensor alerts, approved-scanner inventory | Does this match a known assessment window and authorized source? | Review source system, narrow accessible services, strengthen segmentation |
| Unexpected outbound remote session | Endpoint process/network events, DNS/proxy logs, firewall egress records | Which process, identity and destination initiated the connection? | Isolate affected host when justified, preserve evidence and review egress policy |
| Suspicious account or credential access | Authentication events, privilege changes, endpoint security alerts | Was the action authorized and consistent with the account's role? | Revoke sessions, rotate exposed credentials and investigate related systems |
| Unusual internal discovery | East-west network telemetry, endpoint connection history | Is activity spreading to hosts or segments outside the user's normal work? | Restrict movement, examine identity scope and confirm lateral access paths |
| Exploitation of a known vulnerable service | Vulnerability inventory, service logs, IDS/IPS detections | Is the affected version exposed and was exploitation successful? | Contain exposure, patch or mitigate, and validate through approved testing |
| Weak or reused password material | Password-policy audit, identity alerts, privileged-access review | Could one account expose additional machines or services? | Improve credential controls and reduce account privilege |

## Example alert workflow

```mermaid
flowchart TB
    OBS["Network / endpoint / identity event"] --> CHECK["Confirm expected activity and context"]
    CHECK --> TRIAGE["Assess asset, privilege and impact"]
    TRIAGE --> DECIDE{"Credible compromise?"}
    DECIDE -->|Yes| CONTAIN["Contain, preserve evidence, escalate"]
    DECIDE -->|No| TUNE["Document and tune monitoring"]
    CONTAIN --> REVIEW["Recover, validate, learn"]
    TUNE --> REVIEW
```

## Analyst handoff checklist

1. State what triggered the investigation and the time window.
2. Identify the affected host, identity and business importance.
3. Separate directly observed evidence from inference.
4. Record whether the event was authorized lab, administrator or user activity.
5. Document containment decisions, evidence handling and follow-up owners.

**Skills demonstrated:** translating controlled offensive observations into defender questions, telemetry sources, detection logic and incident-response communication. The matrix is a **proposal**, not proof that each source was configured or integrated in the lab.
