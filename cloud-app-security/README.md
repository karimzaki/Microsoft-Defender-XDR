# Defender for Cloud Apps: use the signal twice

> Two practical uses of Defender for Cloud Apps.

## In plain words

Defender for Cloud Apps sees what users do inside cloud services. This page covers two uses. First: when a user appears in two distant countries within a short time, let that signal trigger your existing sign-in rule. Second: control downloads and uploads when someone works from a private computer.

<details>
<summary><b>Words used on this page</b></summary>

| Word | Meaning |
|---|---|
| Conditional Access | Rules in Entra ID that decide who can sign in, from where and with what proof |
| Tor | A network that hides where a user comes from |

</details>

## Impossible travel that acts

| Weak design | Better design |
|---|---|
| Alert, then an analyst reads it later | Governance action **Confirm user compromised** |
| New Conditional Access policy for this alert | Existing high user risk policy responds |

The action raises user risk in Entra ID. The risk policy in [Microsoft-Entra-ID](https://github.com/karimzaki/Microsoft-Entra-ID) then forces remediation. Tune VPN and corporate egress ranges first, because a false positive now interrupts a real person.

Microsoft is moving anomaly policies to a dynamic detection model and has disabled several legacy ones, such as Tor and suspicious IP activity. Impossible travel was still configurable in December 2026. Check the policy exists before you depend on it.

## Session policies for unmanaged browsers

| Direction | Question | Control |
|---|---|---|
| Download | Can this file leave? | Block or protect by sensitivity label |
| Upload | Can this file hurt us? | Malware inspection |
| Clipboard and print | Is copying needed? | Block for the most sensitive sites |

Design each direction separately. One combined policy is hard to test and harder to explain.

- Browsers go through session control. Desktop and mobile apps need app protection or app-enforced restrictions.
- Route traffic with Conditional Access, **Use Conditional Access App Control**.
- Create an exception group for people with a business need, with an end date.

## OWASP link

Consent phishing and over-permissioned apps are access control problems. Review application permissions against the principle in the OWASP Top 10 category *Broken Access Control*: deny by default, grant the minimum, and log every use.

## Framework alignment

| Framework | Mapping |
|---|---|
| Well-Architected Framework | Security SE:05 and SE:06 |
| Cloud Adoption Framework | Secure and Manage |
| Zero Trust | Verify explicitly; least privilege |
| Microsoft cloud security benchmark | Identity Management (IM), Data Protection (DP) |
| ISO/IEC 27001:2022 Annex A | A.5.23, A.8.12 |

## References

- [Session policies](https://learn.microsoft.com/defender-cloud-apps/session-policy-aad)
- [Anomaly detection policies](https://learn.microsoft.com/defender-cloud-apps/anomaly-detection-policy)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)

[Repository home](../README.md)
