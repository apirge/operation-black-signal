# MITRE ATT&CK mapping

| Tactic | Technique | Rationale |
|---|---|---|
| Initial Access | [T1566.002](https://attack.mitre.org/techniques/T1566/002/) Spearphishing Link | Email link and employee statement; high confidence |
| Initial Access | [T1078.004](https://attack.mitre.org/techniques/T1078/004/) Cloud Accounts | Suspicious login followed by cloud access; high confidence, identity architecture unspecified |
| Discovery | [T1083](https://attack.mitre.org/techniques/T1083/) File and Directory Discovery | Listing client_records; medium confidence, storage architecture unspecified |
| Collection | [T1530](https://attack.mitre.org/techniques/T1530/) Data from Cloud Storage | Successful cloud downloads; high confidence |
| Exfiltration | [TA0010](https://attack.mitre.org/tactics/TA0010/) technique undetermined | Likely unauthorized disclosure; transfer mechanism and final destination unknown |

T1567 is not established merely because the data originated in a cloud service. T1619 may be a more precise discovery mapping if cloud object storage is established. Confidence is qualitative.
