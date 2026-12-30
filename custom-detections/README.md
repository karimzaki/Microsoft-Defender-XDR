# Custom detections

> Three rules I can explain beat thirty I inherited.

| Detection | Frequency | Severity | Technique |
|---|---|---|---|
| [run-dialog-command-lure](run-dialog-command-lure.kql) | Continuous | High | T1204 User Execution |
| [defender-protection-weakened](defender-protection-weakened.kql) | Hourly | Medium | T1562 Impair Defenses |
| [sensitive-group-member-added](sensitive-group-member-added.kql) | Hourly | High | T1098 Account Manipulation |

The unapproved remote access tool detection is in [isoc](https://github.com/karimzaki/isoc) with its runbook.

## Before turning one on

1. Run it over 30 days in advanced hunting and count results.
2. Label ten results true or false by hand.
3. Keep `Timestamp`, `ReportId` and the device or account identifier. The alert needs them.
4. Do not add a time filter. The service applies the lookback.
5. For Continuous frequency use one table, no joins and **no comment lines**. Remove the header first.
6. Each rule can create at most 150 alerts in one run. A rule that reaches it is not tuned.
7. Start without automated response. Add isolation only after a month of clean results.

## Framework alignment

| Framework | Mapping |
|---|---|
| Well-Architected Framework | Security SE:10 and SE:12 |
| Cloud Adoption Framework | Manage and Secure |
| Zero Trust | Assume breach |
| Microsoft cloud security benchmark | Logging and Threat Detection (LT) |
| ISO/IEC 27001:2022 Annex A | A.8.16 |

## References

- [Create custom detections](https://learn.microsoft.com/defender-xdr/custom-detection-rules)

[Repository home](../README.md)
