# Suspicious Authentication with MFA Denial

Proposed severity: Medium. Status: theoretical validation, not deployed.

Group authentication events by account. Within a rolling five-minute window, alert on at least three distinct failed logins, including at least one MFA denial. No successful login required.

```text
GROUP BY user
WINDOW rolling 5 minutes
IF count(failed logins) >= 3 AND count(failed logins with MFA denied) >= 1
THEN alert
```

Vendor-neutral pseudocode, not executable SIEM syntax.

| Scenario | Failures | MFA denials | Expected result |
|---|---:|---:|---|
| Case at 09:17 | 3 | 1 | Alert |
| A: password mistakes within 2 minutes | 3 | 0 | No alert |
| B: attacker fails twice before success | 2 | 1 | No alert |
| C: four failures within 4 minutes | 4 | 2 | Alert |

All three hypothetical scenarios were correctly classified by the learner. The case would alert at 09:17 assuming immediate processing, two minutes before the suspicious login. Scenario B is a false negative. Legitimate MFA denials plus password mistakes can cause false positives. Slow attacks and stolen sessions may evade the rule. Correlate with unknown devices, unfamiliar IPs and unusual downloads. Production implementation requires schema mapping, deduplication, tuning and testing.
