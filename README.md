# Microsoft Defender XDR: from exposure to response

> A list of ten thousand vulnerabilities is not a plan. Ten decisions are.

Defender XDR sees endpoint, identity, email and cloud apps together. The value appears when those signals change what a team does on Monday. This repository covers exposure work, detections I would defend in a review, and the operating details around cases.

## Start here

1. Rank risk with the [vulnerability pipeline](endpoint-security/README.md).
2. Review [custom detections](custom-detections/README.md) and adopt one at a time.
3. Check [identity sensor value](identity-security/README.md).
4. Send people their [case tasks by email](docs/case-task-notifications.md).

## What is inside

| Area | What you get |
|---|---|
| [Vulnerability pipeline](endpoint-security/README.md) | Collect, analyze, plan, deploy, verify, roll back |
| [Exposure hunting](advanced-hunting/README.md) | Four ranking queries |
| [Custom detections](custom-detections/README.md) | Three candidates with tuning notes |
| [Identity security](identity-security/README.md) | Defender for Identity readiness and queries |
| [Email security](email-security/README.md) | Threat view and spoofing query |
| [Cloud app security](cloud-app-security/README.md) | Session design and impossible travel |
| [Case notifications](docs/case-task-notifications.md) | Email on task assignment |

## How the content is built

1. **Problem first.** Each guide starts from a situation met in real delivery work, with every identifying detail removed.
2. **Decision, then configuration.** The reason for a control comes before the setting.
3. **Safe rollout.** Report-only or audit mode, a pilot, a success test and a way back.
4. **Framework check.** Designs are reviewed against the Well-Architected Framework (WAF), Cloud Adoption Framework (CAF), Zero Trust and the Microsoft cloud security benchmark. The method is in [Security-Architecture](https://github.com/karimzaki/Security-Architecture).

**Validation status (December 2026):** KQL passes the Kusto parser against columns published on Microsoft Learn, and PowerShell passes the PowerShell 7 parser. Nothing here has been run against your tenant. Test it before production.

**Privacy:** no customer names, users, devices, addresses, tenant IDs or evidence. Values in `<ANGLE_BRACKETS>` are placeholders.

## Related repositories

| Repository | Focus |
|---|---|
| [isoc](https://github.com/karimzaki/isoc) | SOC runbooks, hunting and anonymized cases |
| [Microsoft-Entra-ID](https://github.com/karimzaki/Microsoft-Entra-ID) | Identity, Conditional Access and privileged roles |
| [Microsoft-Intune](https://github.com/karimzaki/Microsoft-Intune) | Device hardening, remediations and BYOD |
| [Active-Directory](https://github.com/karimzaki/Active-Directory) | AD hardening and domain controller modernization |
| [Microsoft-Sentinel](https://github.com/karimzaki/Microsoft-Sentinel) | Analytics rules, cost and coverage |
| [Microsoft-Purview](https://github.com/karimzaki/Microsoft-Purview) | Labels, DLP and Endpoint DLP |
| [exchangeonline](https://github.com/karimzaki/exchangeonline) | Mail security and migrations |
| [Security-Automation](https://github.com/karimzaki/Security-Automation) | Safe automation patterns and scripts |
| [Security-Architecture](https://github.com/karimzaki/Security-Architecture) | Framework model, decisions and field lessons |

## Author

**Karim Zaki**, Microsoft security architect. I design and run Microsoft security for hybrid environments. These are my working notes, written so another engineer can use them.

Views are my own. Microsoft product names belong to Microsoft.
