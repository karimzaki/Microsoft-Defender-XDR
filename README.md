# Microsoft Defender XDR

Microsoft Defender XDR combines security signals from computers, accounts, email and cloud apps. It shows a lot of information. This repository helps you decide what to do first, add a few useful alerts, and work on cases as a team.

## Portfolio and publishing

- [Project and concept showcase](portfolio/README.md) — curated project briefs, WordPress article outlines and LinkedIn descriptions.
- [Master portfolio catalog](https://github.com/karimzaki/Security-Architecture/blob/main/portfolio/catalog.md) — cross-repository project index and publication workflow.

Technical resources remain the source of truth. Portfolio entries are drafts for review, not claims of public release or production validation.

## Where to start

1. Rank risk with the [vulnerability pipeline](endpoint-security/README.md).
2. Review [custom detections](custom-detections/README.md) and adopt one at a time.
3. Check [identity sensor value](identity-security/README.md).
4. Send people their [case tasks by email](docs/case-task-notifications.md).

## Contents

| Area | What is there |
|---|---|
| [Vulnerability pipeline](endpoint-security/README.md) | Collect, analyze, plan, deploy, verify, roll back |
| [Exposure hunting](advanced-hunting/README.md) | Four ranking queries |
| [Custom detections](custom-detections/README.md) | Three candidates with tuning notes |
| [Identity security](identity-security/README.md) | Defender for Identity readiness and queries |
| [Email security](email-security/README.md) | Threat view and spoofing query |
| [Cloud app security](cloud-app-security/README.md) | Session design and impossible travel |
| [Case notifications](docs/case-task-notifications.md) | Email on task assignment |

## Before you use it

Replace the values in `<ANGLE_BRACKETS>` with your own and try everything in a test environment first. The queries are checked with Microsoft's KQL parser and the scripts with the PowerShell parser (December 2026), but they have not been run in your tenant.

I write these guides from my experience with Microsoft security. The examples are general and do not describe a specific organization. I also check designs against the Well-Architected Framework, the Cloud Adoption Framework, Zero Trust and the Microsoft cloud security benchmark; [Security-Architecture](https://github.com/karimzaki/Security-Architecture) explains how.

## My other repositories

| Repository | Subject |
|---|---|
| [isoc](https://github.com/karimzaki/isoc) | SOC runbooks, hunting and practical scenarios |
| [Microsoft-Entra-ID](https://github.com/karimzaki/Microsoft-Entra-ID) | Identity, Conditional Access and privileged roles |
| [Microsoft-Intune](https://github.com/karimzaki/Microsoft-Intune) | Device hardening, remediations and BYOD |
| [Active-Directory](https://github.com/karimzaki/Active-Directory) | AD hardening and domain controller modernization |
| [Microsoft-Sentinel](https://github.com/karimzaki/Microsoft-Sentinel) | Analytics rules, cost and coverage |
| [Microsoft-Purview](https://github.com/karimzaki/Microsoft-Purview) | Labels, DLP and Endpoint DLP |
| [exchangeonline](https://github.com/karimzaki/exchangeonline) | Mail security and migrations |
| [Security-Automation](https://github.com/karimzaki/Security-Automation) | Safe automation patterns and scripts |
| [Security-Architecture](https://github.com/karimzaki/Security-Architecture) | Framework model, decisions and field lessons |

Karim Zaki, Microsoft security architect. These are my own views. Corrections are welcome: open an issue.
