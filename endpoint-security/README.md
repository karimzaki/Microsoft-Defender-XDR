# Vulnerability pipeline

> How to turn thousands of software weaknesses into a short list of work.

## In plain words

Defender can list thousands of software weaknesses. Nobody can fix thousands of items. But one update to one product often fixes many of them. This guide groups weaknesses by product, gives each product an owner and a date, tests the update on a few computers, and then checks that the weakness is really gone.

<details>
<summary><b>Words used on this page</b></summary>

| Word | Meaning |
|---|---|
| PIM | Privileged Identity Management: administrator rights only when needed and for a limited time |
| Managed identity | An Azure account for a program. No password to store |

</details>

```mermaid
flowchart LR
  A[Collect] --> B[Analyze] --> C[Plan] --> D[Pilot] --> E{Verified?}
  E -- Yes --> F[Deploy rings] --> G[Verify and close]
  E -- No --> H[Roll back] --> C
```

| Stage | What happens | Identity used | Gate |
|---|---|---|---|
| Collect | Export findings with a read-only app | `Vulnerability.Read.All` | Export is complete |
| Analyze | Group CVEs by product and fix | Same | Top ten products agreed |
| Plan | Choose update, configuration or exception | None | Owner and date per product |
| Pilot | Deploy to a small mixed group | Named admin with PIM | No blocker, version verified |
| Deploy | Ring by ring | Named admin with PIM | [patch-verification](../advanced-hunting/patch-verification.kql) falls |
| Close | Evidence attached | None | Zero remaining, or a signed exception |

## Design decisions

- **Two identities.** The collector can only read. A stolen secret must not be able to deploy software. Prefer a managed identity or certificate over a secret.
- **Use the export API for scale.** The per-device vulnerability call can return *413 Request Entity Too Large*. The JSON export accepts up to 200,000 records per page, at 30 calls per minute and 1,000 per hour.
- **Do not store download links.** File export links carry their own access token. Treat them as passwords.
- **Remediation options are not equal.** Prefer vendor update, then configuration, then removal. Removal is underrated.

Collector script: [Security-Automation](https://github.com/karimzaki/Security-Automation). Endpoint fixes: [Microsoft-Intune](https://github.com/karimzaki/Microsoft-Intune).

## Service levels I start with

| Class | Target |
|---|---|
| Exploited, internet-facing | 48 hours, or mitigate |
| Exploitable critical | 7 days |
| Other critical and high | 30 days |
| Medium | Normal monthly cycle |

These are proposals for a policy discussion. They are not Microsoft requirements.

## Framework alignment

| Framework | Mapping |
|---|---|
| Well-Architected Framework | Security SE:01, SE:08 and SE:11; Operational Excellence |
| Cloud Adoption Framework | Govern and Manage |
| Zero Trust | Assume breach; least privilege |
| Microsoft cloud security benchmark | Posture and Vulnerability Management (PV) |
| ISO/IEC 27001:2022 Annex A | A.8.8, A.8.32 |

## References

- [Export software vulnerabilities](https://learn.microsoft.com/defender-endpoint/api/get-assessment-software-vulnerabilities)
- [Download export files](https://learn.microsoft.com/defender-endpoint/api/download-assessment-export-files)
- [Vulnerability management](https://learn.microsoft.com/defender-vulnerability-management/defender-vulnerability-management)

[Repository home](../README.md)
