# Defender for Identity readiness

> A checklist to confirm that Defender can see every domain controller.

## In plain words

Defender for Identity watches the servers that check passwords inside your network. If one server has no sensor, attacks through that server are invisible. This page is a checklist to confirm that every server is watched and sends complete data.

<details>
<summary><b>Words used on this page</b></summary>

| Word | Meaning |
|---|---|
| NTLM | Old Windows sign-in method that attackers can misuse |
| Managed identity | An Azure account for a program. No password to store |

</details>

## Readiness list

| Check | Why |
|---|---|
| Sensor on **every** domain controller, and on AD FS, AD CS and Entra Connect servers | One missing controller is a blind path |
| Windows auditing complete, including event 8004 for NTLM | Adds the server name to NTLM activity |
| Directory service account or managed identity works | Lateral movement paths need it |
| No open item in *Health issues* | An unhealthy sensor looks like a quiet network |
| Honeytoken accounts tagged | Any use is a high-quality alert |
| Entity tags on sensitive accounts and servers | Raises priority correctly |

With sensor v3.x on Windows Server 2019 or later, the portal can configure Windows auditing for you. Turn on **Automatic Windows auditing configuration** and confirm the result.

## Queries

| Query | Purpose |
|---|---|
| [identity-sensor-sources](identity-sensor-sources.kql) | Which domain controllers send identity data? |
| [Risky account setting changes](https://github.com/karimzaki/Active-Directory/blob/main/assessment/risky-account-setting-changes.kql) | Delegation and password flag changes |
| [NTLM by target](https://github.com/karimzaki/Active-Directory/blob/main/assessment/ntlm-by-target.kql) | Remaining NTLM dependencies |

## Where it fits

Entra ID Protection sees the cloud sign-in. Defender for Identity sees the domain controller. Defender for Endpoint sees the device. A spray that starts in the cloud and ends in a local logon needs all three on one timeline.

## Framework alignment

| Framework | Mapping |
|---|---|
| Well-Architected Framework | Security SE:05 and SE:10; Reliability |
| Cloud Adoption Framework | Secure and Manage |
| Zero Trust | Assume breach |
| Microsoft cloud security benchmark | Identity Management (IM), Logging and Threat Detection (LT) |
| ISO/IEC 27001:2022 Annex A | A.8.15, A.8.16 |

## References

- [Event auditing](https://learn.microsoft.com/defender-for-identity/deploy/configure-windows-event-collection)
- [Health issues](https://learn.microsoft.com/defender-for-identity/health-alerts)

[Repository home](../README.md)
