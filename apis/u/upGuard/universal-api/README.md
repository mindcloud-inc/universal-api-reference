# <img src="https://images.mindcloud.co/apps/icons/id1brds-tlf-1774385072022_1774385077609.png" alt="UpGuard logo" width="28" height="28"> UpGuard: Universal API

Monitor cyber risk across vendors, assets, and workforce

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/upGuard/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.upguard.com
- **Vendor API docs:** https://cyber-risk.upguard.com/api/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Available Risks](actions/list-available-risks.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/upGuard/actions/list-available-risks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Available Risk

| Action | Operation | Description |
| --- | --- | --- |
| [List Available Risks](actions/list-available-risks.md) | read | Retrieves available risk definitions from the UpGuard platform. |

### Breached Identity

| Action | Operation | Description |
| --- | --- | --- |
| [List Breached Identities](actions/list-breached-identities.md) | read | Retrieves breached identities from your UpGuard account. |

### Domain

| Action | Operation | Description |
| --- | --- | --- |
| [List Domains](actions/list-domains.md) | read | Retrieves domains from your UpGuard account. |
| [Retrieve Domain Details](actions/retrieve-domain-details.md) | read | Retrieves details for a domain in UpGuard. |
| [Update Domain Labels](actions/update-domain-labels.md) | update | Updates labels for a domain in UpGuard. |

### Identity Breach

| Action | Operation | Description |
| --- | --- | --- |
| [Get Identity Breach Details](actions/get-identity-breach-details.md) | read | Retrieves details for an identity breach in UpGuard. |

### Ip

| Action | Operation | Description |
| --- | --- | --- |
| [List IPs](actions/list-ips.md) | read | Retrieves IP addresses from your UpGuard account. |
| [Retrieve IP Details](actions/retrieve-ip-details.md) | read | Retrieves details for an IP address in UpGuard. |
| [Update IP Labels](actions/update-ip-labels.md) | update | Updates labels for an IP address in UpGuard. |

### Ip Range

| Action | Operation | Description |
| --- | --- | --- |
| [List IP Ranges](actions/list-ip-ranges.md) | read | Retrieves IP ranges from your UpGuard account. |

### Label

| Action | Operation | Description |
| --- | --- | --- |
| [List Labels](actions/list-labels.md) | read | Retrieves registered labels from your UpGuard account. |

### Onboarding Request

| Action | Operation | Description |
| --- | --- | --- |
| [Get Onboarding Request](actions/get-onboarding-request.md) | read | Retrieves an onboarding request from UpGuard. |
| [List Onboarding Requests](actions/list-onboarding-requests.md) | read | Retrieves onboarding requests from your UpGuard account. |

### Organisation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organisation](actions/get-organisation.md) | read | Retrieves your organisation details from UpGuard. |

### Risk

| Action | Operation | Description |
| --- | --- | --- |
| [Get Risk Details](actions/get-risk-details.md) | read | Retrieves details for an UpGuard risk. |
| [List Active Risks](actions/list-active-risks.md) | read | Retrieves active risks for your UpGuard account. |

### Risk Diff

| Action | Operation | Description |
| --- | --- | --- |
| [List Risk Changes](actions/list-risk-changes.md) | read | Retrieves risk changes for your UpGuard account. |

### Typosquat Domain

| Action | Operation | Description |
| --- | --- | --- |
| [List Typosquat Domains](actions/list-typosquat-domains.md) | read | Retrieves typosquat domains from your UpGuard account. |
| [Retrieve Typosquat Details](actions/retrieve-typosquat-details.md) | read | Retrieves typosquat details for a domain in UpGuard. |

### Vendor

| Action | Operation | Description |
| --- | --- | --- |
| [Get Vendor Details](actions/get-vendor-details.md) | read | Retrieves details for a vendor in UpGuard. |
| [List Monitored Vendors](actions/list-monitored-vendors.md) | read | Retrieves monitored vendors from your UpGuard portfolio. |
| [Start Monitoring Vendor](actions/start-monitoring-vendor.md) | create | Starts monitoring a vendor in UpGuard. |
| [Stop Monitoring Vendor](actions/stop-monitoring-vendor.md) | delete | Stops monitoring a vendor in UpGuard. |
| [Update Vendor Attributes](actions/update-vendor-attributes.md) | update | Updates attributes for a vendor in UpGuard. |
| [Update Vendor Labels](actions/update-vendor-labels.md) | update | Updates labels for a vendor in UpGuard. |
| [Update Vendor Tier](actions/update-vendor-tier.md) | update | Updates the tier for a vendor in UpGuard. |

### Vendor Domain

| Action | Operation | Description |
| --- | --- | --- |
| [List Vendor Domains](actions/list-vendor-domains.md) | read | Retrieves domains for a monitored vendor in UpGuard. |
| [Retrieve Vendor Domain Details](actions/retrieve-vendor-domain-details.md) | read | Retrieves details for a vendor domain in UpGuard. |

### Vendor Ip

| Action | Operation | Description |
| --- | --- | --- |
| [List Vendor IPs](actions/list-vendor-ips.md) | read | Retrieves IP addresses for a vendor in UpGuard. |
| [Retrieve Vendor IP Details](actions/retrieve-vendor-ip-details.md) | read | Retrieves details for a vendor IP address in UpGuard. |

### Vendor Questionnaire

| Action | Operation | Description |
| --- | --- | --- |
| [Get Vendor Questionnaire Metadata](actions/get-vendor-questionnaire-metadata.md) | read | Retrieves metadata for a vendor questionnaire in UpGuard. |
| [List Vendor Questionnaires](actions/list-vendor-questionnaires.md) | read | Retrieves vendor questionnaires from your UpGuard account. |
| [Send Security Questionnaire To Vendor](actions/send-security-questionnaire-to-vendor.md) | create | Sends a security questionnaire to a vendor in UpGuard. |

### Vendor Questionnaire Answer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Vendor Questionnaire Questions And Answers](actions/get-vendor-questionnaire-questions-and-answers.md) | read | Retrieves questionnaire questions and answers from UpGuard. |

### Vendor Risk

| Action | Operation | Description |
| --- | --- | --- |
| [List Vendor Risks](actions/list-vendor-risks.md) | read | Retrieves active risks for a vendor in UpGuard. |

### Vendor Risk Diff

| Action | Operation | Description |
| --- | --- | --- |
| [List Monitored Vendor Risk Changes](actions/list-monitored-vendor-risk-changes.md) | read | Retrieves risk changes for monitored vendors in UpGuard. |

### Vendor Risk Overview

| Action | Operation | Description |
| --- | --- | --- |
| [Get Portfolio Risk Profile Overview](actions/get-portfolio-risk-profile-overview.md) | read | Retrieves a portfolio risk overview from UpGuard. |

### Vendor Vulnerability

| Action | Operation | Description |
| --- | --- | --- |
| [List Vendor Vulnerabilities](actions/list-vendor-vulnerabilities.md) | read | Retrieves potential vulnerabilities for a vendor in UpGuard. |

### Vendor With Risk

| Action | Operation | Description |
| --- | --- | --- |
| [List Vendors Affected By Risk](actions/list-vendors-affected-by-risk.md) | read | Retrieves vendors affected by a risk in UpGuard. |

### Vulnerability

| Action | Operation | Description |
| --- | --- | --- |
| [List Vulnerabilities](actions/list-vulnerabilities.md) | read | Retrieves potential vulnerabilities from your UpGuard account. |

