# Tell people they own a task

> Send an email when someone receives a security task.

## In plain words

In Defender, a team lead can give a colleague a task inside a security case. If the colleague does not have the portal open, the task can wait for days. This page shows two ways to send an email automatically when a task is assigned, and how to stop duplicate emails.

<details>
<summary><b>Words used on this page</b></summary>

| Word | Meaning |
|---|---|
| RBAC | Role-based access control: rights given through roles |

</details>

## Problem

An incident lead assigns a case task. The assignee works in another tool and finds it two days later.

## Two designs

| | A. Scheduled rule and playbook | B. Playbook on the case |
|---|---|---|
| Trigger | [case-task-assigned](https://github.com/karimzaki/Microsoft-Sentinel/blob/main/analytics-rules/case-task-assigned.kql) every five minutes | Case event or schedule in the generated playbook |
| Needs `SecurityCaseEvent` ingestion | Yes | No |
| Duplicate protection | Five-minute window on new events | Marker comment on the case |
| Best for | Teams with Sentinel rules in place | Smaller teams |

## Message

Include case number, task title, who assigned it and the portal link. **Do not** include evidence, indicators or customer names. Mail is copied and forwarded.

## Send mail with least privilege

An application with Graph `Mail.Send` can send as **any** mailbox. Limit it to one shared mailbox with [RBAC for Applications](https://github.com/karimzaki/exchangeonline/blob/main/security/application-mail-access.md).

## Test

| Test | Expected |
|---|---|
| Assign to another person | One email |
| Assign to yourself | No email |
| Change only the due date | No email |
| Reassign | New owner gets one email |
| Close the task, then edit it | No email |

## Framework alignment

| Framework | Mapping |
|---|---|
| Well-Architected Framework | Operational Excellence; Security SE:12 |
| Cloud Adoption Framework | Manage |
| Zero Trust | Least privilege |
| Microsoft cloud security benchmark | Incident Response (IR) |
| ISO/IEC 27001:2022 Annex A | A.5.24, A.5.26 |

## References

- [Case management](https://learn.microsoft.com/defender-xdr/manage-cases)
- [RBAC for Applications](https://learn.microsoft.com/exchange/permissions-exo/application-rbac)

[Repository home](../README.md)
