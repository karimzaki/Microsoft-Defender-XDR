# Microsoft Defender XDR

Private engineering repository for reusable security detections, investigation queries and operational guidance.

## Structure

| Directory | Purpose |
|---|---|
| [advanced-hunting/](advanced-hunting/) | KQL hunting queries organized by data source and threat use case |
| [custom-detections/](custom-detections/) | Detection rules with entity mappings, prerequisites and tuning notes |
| [endpoint-security/](endpoint-security/) | Defender for Endpoint configuration, assessment and response guidance |
| [identity-security/](identity-security/) | Defender for Identity assessment and investigation resources |
| [cloud-app-security/](cloud-app-security/) | Defender for Cloud Apps hunting and policy guidance |
| [email-security/](email-security/) | Defender for Office 365 investigation and protection guidance |

## Standards

- Use sanitized examples only; never commit secrets, customer data or live tenant identifiers.
- Document prerequisites, licensing, required permissions, data sources and expected output.
- Validate queries and custom detections in a test environment before production deployment.
- Verify guidance against [Microsoft Learn](https://learn.microsoft.com/defender-xdr/).
