# Red Team / Blue Team Lab Analysis

**Brint McCants** | B.S. Cybersecurity (in progress), American Military University  
**Course:** ISSC 262 — Red and Blue Team Security | **Evidence period:** November 2026  
**Project type:** Authorized academic virtual-lab analysis and defensive recommendations

## Why this project matters

I used isolated training environments to study two sides of security work: how an intrusion can progress when controls are weak, and how defenders can recognize and interrupt that progression. My deliverable is a set of original, sanitized analyses connecting the activity I documented in the labs to practical security controls and incident-response decisions.

This is **lab experience**, not a claim of professional penetration-testing engagements or deployment on customer networks.

## Exercises supported by my lab reports

| Exercise | What I examined | Defensive significance |
| --- | --- | --- |
| [Egress filtering and malware simulation](docs/egress-and-session-analysis.md) | Nmap observations from different hosts, pfSense LAN rules, controlled remote sessions and post-compromise discovery | Firewall policy validation, egress visibility, endpoint alerts and lateral-movement detection |
| [Vulnerable Windows hosts and known software flaws](docs/vulnerable-hosts-analysis.md) | Windows Vista, Server 2012 and Server 2016 lab hosts; Metasploit/Meterpreter evidence; password-hash analysis; Heartbleed and Shellshock exercises | Asset inventory, patch prioritization, least privilege, credential protection and segmentation |
| [Blue-team detection and response matrix](docs/blue-team-detection-matrix.md) | How the observed behavior could generate useful defender signals | Correlation, triage, containment and measurable follow-up |
| [Honeypot research concept](docs/honeypot-research-concept.md) | My separate academic outline on deception and incident handling | Threat visibility, deployment risks, containment and evidence handling |

## Tools and technologies encountered

Kali Linux, Nmap, pfSense, Metasploit, Meterpreter, msfvenom, John the Ripper, Windows systems, and basic vulnerability/incident analysis. Tool names reflect activities documented in course reports, **not expert or production proficiency**.

## What I learned

1. An allowed network path may remain usable by an intruder even when other traffic is blocked.
2. Once an account or host is compromised, identity and internal access controls become critical.
3. Vulnerability remediation needs context: asset criticality, exposure, and the impact of patching.
4. Defender visibility must join network, host, identity and change-management evidence.
5. Good incident communication explains the business risk and what to verify next.

## Evidence and limitations

- Original course write-ups reviewed: *Exploiting Vulnerable Hosts* and *Performing Malware-Based Attacks*, November 2026, plus a later honeypot research outline.
- The platform-generated summaries for both lab exercises displayed **83% progress**. Their core hands-on demonstration and applied-learning sections were documented; the separate challenge/analysis sections were marked **incomplete**. This repository does not claim a 100% lab completion rate.
- Any internal addresses and screen captures in the originals have been excluded. No credential, payload, exploit command sequence, personal data, proprietary lab handouts or course-platform screenshots are published here.
- The proposed detection plan and honeypot concept are **design exercises**, not systems I deployed and operated.

**Portfolio:** [GitHub profile](https://github.com/Brint-McCants) | [Related OT/ICS academic case study](https://github.com/Brint-McCants/ics-scada-security-case-study)
