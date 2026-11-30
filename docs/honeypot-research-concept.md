# Honeypots and Incident Handling: Research Concept

**Document status:** Original summary of my ISSC 262 academic **research outline**, dated November 29, 2026. This was a writing/research exercise, not a working honeypot deployment or a completed final research paper.

## Central argument

A monitored decoy with no legitimate business workload can make unexpected interaction easier to notice. Its value is the additional context it provides to incident handlers—not a promise to stop intrusions by itself.

## Design considerations

- **Low-interaction decoys** expose limited emulated behavior and generally reduce operating risk.
- **High-interaction decoys** may provide deeper observations but require stronger isolation, oversight and evidence handling.
- A **honeynet** links multiple controlled decoys to explore broader behavior, raising complexity and containment obligations.
- Events should feed a documented analyst-review process; alerts without ownership are not a detection strategy.

## What should be measured

| Measure | Decision it supports |
| --- | --- |
| Relevant unexpected connections | Is the decoy attracting useful signal? |
| Actionable indicators with context | Can analysts investigate related production events? |
| False-positive or benign activity | Are alerts correctly understood and triaged? |
| Investigation and containment time | Does this support faster response? |
| Isolation and outbound restriction checks | Could a compromised decoy create additional risk? |

## Operational safeguards

Use a segmented environment, restrict outbound reachability, avoid real confidential data, synchronize logs, preserve evidence and establish shutdown criteria. Legal/privacy review and explicit authorization must come before any real deployment.

## Limitations

Honeypots cannot see activity that never touches them. Skilled actors may recognize a decoy; a poorly maintained or insecure decoy can create a new exposure. This concept is intended to supplement defense in depth and incident response, not replace them.

**Research foundation:** My ISSC 262 *Honeypots Are an Incident Handler's Best Friend* outline, with NIST incident-handling guidance and the MITRE Engage adversary-engagement framework as research sources. No laboratory execution or deployed honeypot is claimed.
