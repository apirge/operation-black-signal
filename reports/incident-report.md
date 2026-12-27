# Incident investigation report — Operation Black Signal

**Classification:** Simulated training case | **Severity:** High | **Affected identity:** j.morgan | **Case date:** 2026-12-14 (UTC)

## Executive summary
A deceptive mailbox-verification email was followed by a visit to a suspicious domain, failed authentication attempts, an MFA denial and a successful login from an unfamiliar IP and unknown device. Two confidential files were subsequently downloaded. The employee reported entering credentials and approving MFA under the belief that it was mailbox verification, and denied downloading client contracts. The correlated activity supports a high-confidence account compromise assessment and likely unauthorized disclosure.

## Methodology
Correlate email, proxy, endpoint, authentication and cloud audit events with the employee statement using account, source IP, device and timestamps. Compare suspicious authentication against the normal corporate device. Separate observations from inferred attacker intent. This report is compiled from completed exercise notes and cross-checked against the six supplied synthetic evidence files.

## Findings
- 09:03: mailbox verification email from support@northbridge-access.example.
- 09:08: proxy allowed northbridge-access.example from NB-LT-024; 09:09 endpoint alert for newly observed domain.
- 09:14–09:17: three failed authentications from 198.51.100.47, including one MFA denial; 09:19 successful authentication with MFA approval from the same unfamiliar IP and unknown device.
- 09:22: client_records listed; 09:26 and 09:29: client_contacts.csv and contracts.zip downloaded; 09:31: finance_payroll access denied.
- 10:10: endpoint scan reported no malware detections. This does not prove absence of malware.

## Impact and severity
High severity is justified by suspected compromise of a legitimate identity and successful downloads of sensitive business records. Total reported transfer: 245,000 + 18,400,000 = 18,645,000 bytes (18.645 MB, decimal). The email-to-successful-login interval was 16 minutes. Payroll access was denied; no successful payroll access is established. The ultimate destination, retention of downloaded data, broader compromise and exact credential capture mechanism remain unknown.

## Response recommendations (not executed)
| Phase | Actions |
|---|---|
| Containment | Disable affected account or restrict access; revoke active sessions and tokens; preserve logs; block suspicious domain and investigate related accounts. |
| Eradication | Verify employee identity independently, reset password and MFA registration, review account changes, grants and persistence. |
| Recovery | Restore least-privilege access after verification; monitor anomalous logins and downloads; validate normal operations. |
| Lessons learned | Improve phishing filtering and external sender warnings, domain reputation filtering, employee training, device enrollment and conditional access. Prefer phishing-resistant MFA where feasible. |

## Detection and follow-up
The analyst-designed rule requires three failed logins for one account within five minutes and at least one MFA denial. It would theoretically trigger at 09:17, two minutes before the suspicious success. Validate against actual telemetry before deployment; investigate other identities, audit token activity and determine data disclosure scope.

## Limitations
Fictional AI-assisted case; no live response actions or SIEM deployment. Findings were cross-checked against the supplied synthetic evidence; no live telemetry or independent forensic acquisition exists. No attribution to a real actor. See [timeline](../timeline/incident-timeline.csv), [ATT&CK mapping](../mitre-attack/mapping.md) and [detection rule](../detection/authentication-rule.md).

## Scope and baseline
The case opened at 10:15 UTC; the employee interview was recorded at 10:25. The normal 08:02 and 10:02 logins used NB-LT-024 and 10.20.1.24. The 08:45 project_notes.pdf download used that internal IP and is excluded from the suspicious byte total. Other users' activity does not establish compromise. The employee denied downloading contracts specifically; the statement does not explicitly deny downloading client_contacts.csv. See [source evidence](../evidence/).
