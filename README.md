# Operation Black Signal

## Cybersecurity Incident Investigation

A simulated cybersecurity incident investigation conducted as a hands-on learning project to develop practical skills in security operations, threat analysis, and incident response.

## Project Overview

This project investigates a credential phishing attack against a fictional organization, Northbridge. The incident involves employee account compromise, MFA manipulation, unauthorized cloud access, and potential data exfiltration.

## Investigation Summary

| Category | Finding |
|---|---|
| Incident Type | Credential Phishing and Account Compromise |
| Severity | High |
| Affected Account | j.morgan |
| Time to Account Compromise | 16 minutes |
| Files Downloaded | 2 |
| Potential Data Exfiltration | 18.645 MB |
| Malware Detected | No detections in endpoint scan |

## Evidence Analyzed

- Authentication logs
- Email logs
- Web proxy logs
- Cloud audit logs
- Endpoint security alerts
- Employee statement

## Skills Demonstrated

- Security log analysis
- Phishing investigation
- Log correlation
- Incident timeline reconstruction
- Indicators of Compromise (IOC) identification
- MITRE ATT&CK classification
- Incident severity assessment
- Incident response planning
- Security control recommendations
- SIEM detection rule design and theoretical validation

## Key Findings

The investigation identified a suspected phishing campaign that resulted in unauthorized access to an employee's cloud account. The suspected attacker exploited compromised credentials and an approved MFA request to access and download confidential company files.

## Tools and Frameworks

- CSV log analysis
- MITRE ATT&CK
- Incident Response Lifecycle
- SIEM Detection Logic

## Project Status

Investigation and portfolio documentation completed. Detection validation was theoretical.

## Disclaimer

This project is a fictional, AI-assisted cybersecurity training exercise. All evidence, identities, domains, and IP addresses are simulated. Detection rules were evaluated theoretically rather than deployed in a live SIEM environment.

## Repository guide

- [Incident report](reports/incident-report.md)
- [Original synthetic evidence](evidence/)
- [Reconstructed timeline](timeline/incident-timeline.csv)
- [MITRE ATT&CK mapping](mitre-attack/mapping.md)
- [IOC register](iocs/indicators.csv)
- [Detection rule and validation](detection/authentication-rule.md)

## Learning approach
The learner examined six evidence sources, developed hypotheses, reconstructed the timeline, calculated data impact, selected ATT&CK techniques and designed and evaluated a detection rule through guided exercises. AI provided mentoring, feedback and assistance compiling the final documentation. No live systems were contacted.
