# Email threats: control by technique

> Six types of email attack, and the first control for each.

## In plain words

"Phishing" is a general word for several different attacks. A control that stops one may do nothing against another. This page lists six common methods. For each one it says what the user sees, which control to use first, and where to look for signs.

<details>
<summary><b>Words used on this page</b></summary>

| Word | Meaning |
|---|---|
| MFA | Multifactor authentication: a second proof besides the password |
| DMARC | Tells other mail systems what to do with mail that fails the checks |

</details>

| Technique | What the user sees | First control | Signal |
|---|---|---|---|
| Adversary in the middle | A real sign-in page through a proxy | Phishing-resistant MFA for admins, then everyone | Sign-in risk, unusual session |
| ClickFix | "Press Win+R and paste this" | Attack surface reduction, user message, script control | [Run dialog detection](../custom-detections/run-dialog-command-lure.kql) |
| QR code in mail | An image that opens on a phone | Defender for Office 365, protected mobile browser | User report |
| Device code phishing | "Enter this code to join" | Block device code flow | [Entra query](https://github.com/karimzaki/Microsoft-Entra-ID/blob/main/identity-protection/hunting/device-code-flow-usage.kql) |
| Business email compromise | A normal message, no link | Impersonation protection, payment call-back rule | Mail rule changes |
| Spoofed own domain | Mail from "us" | DMARC at reject, honor DMARC | [own-domain-spoofing](own-domain-spoofing.kql) |

## E3 or E5

Safe Links, Safe Attachments and impersonation protection need Defender for Office 365. Without it, invest first in DMARC, blocked legacy authentication, phishing-resistant methods and the payment call-back rule. They cost effort, not licenses.

Policy settings are in [exchangeonline](https://github.com/karimzaki/exchangeonline). Investigation is in [isoc](https://github.com/karimzaki/isoc).

## Framework alignment

| Framework | Mapping |
|---|---|
| Well-Architected Framework | Security SE:05 and SE:10 |
| Cloud Adoption Framework | Secure and Manage |
| Zero Trust | Verify explicitly; assume breach |
| Microsoft cloud security benchmark | Logging and Threat Detection (LT), Incident Response (IR) |
| ISO/IEC 27001:2022 Annex A | A.8.7, A.8.23 |

## References

- [Recommended email settings](https://learn.microsoft.com/defender-office-365/recommended-settings-for-eop-and-office365)
- [Block device code flow](https://learn.microsoft.com/entra/identity/conditional-access/policy-block-authentication-flows)

[Repository home](../README.md)
