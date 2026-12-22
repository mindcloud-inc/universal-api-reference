# <img src="https://images.mindcloud.co/apps/icons/action1-icon_1776869416770.png" alt="Action1 logo" width="28" height="28"> Action1: Universal API

Manage endpoints, deploy patches, run automations, and track vulnerabilities

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/action1/latest
- **Category:** IT Operations / IT Service Management
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.action1.com/
- **Vendor API docs:** https://app.action1.com/apidocs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User Settings](actions/get-current-user-settings.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/action1/actions/get-current-user-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Audit Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Audit Events](actions/list-audit-events.md) | read | Retrieves audit trail events from Action1. |

### Automation Instance

| Action | Operation | Description |
| --- | --- | --- |
| [List Automation Instances](actions/list-automation-instances.md) | read | Retrieves automation instances from Action1 for an organization. |

### Automation Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [List Automation Schedules](actions/list-automation-schedules.md) | read | Retrieves automation schedules from Action1 for an organization. |

### Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [Get Endpoint](actions/get-endpoint.md) | read | Retrieves a managed endpoint from Action1 by ID. |
| [List Endpoints](actions/list-endpoints.md) | read | Retrieves managed endpoints from Action1 for an organization. |

### Endpoint Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Endpoint Group](actions/get-endpoint-group.md) | read | Retrieves an endpoint group from Action1 by ID. |
| [List Endpoint Groups](actions/list-endpoint-groups.md) | read | Retrieves endpoint groups from Action1 for an organization. |

### Endpoint Group Content

| Action | Operation | Description |
| --- | --- | --- |
| [List Endpoint Group Contents](actions/list-endpoint-group-contents.md) | read | Retrieves endpoint group contents from Action1 by group ID. |

### Endpoint Status

| Action | Operation | Description |
| --- | --- | --- |
| [Check Endpoint Status](actions/check-endpoint-status.md) | read | Retrieves endpoint addition status from Action1 for an organization. |

### Installed Software Row

| Action | Operation | Description |
| --- | --- | --- |
| [List Endpoint Installed Software Rows](actions/list-endpoint-installed-software-rows.md) | read | Retrieves installed software rows from Action1 for a specific endpoint. |
| [List Installed Software Rows](actions/list-installed-software-rows.md) | read | Retrieves installed software rows from Action1 for an organization. |

### Missing Update

| Action | Operation | Description |
| --- | --- | --- |
| [Get Missing Update](actions/get-missing-update.md) | read | Retrieves available update versions from Action1 for a package. |
| [List Endpoint Missing Updates](actions/list-endpoint-missing-updates.md) | read | Retrieves missing updates from Action1 for a specific endpoint. |
| [List Missing Updates](actions/list-missing-updates.md) | read | Retrieves missing updates from Action1 for an organization. |

### Missing Update Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [List Missing Update Version Endpoints](actions/list-missing-update-version-endpoints.md) | read | Retrieves endpoints missing a specific update version in Action1. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from the current Action1 enterprise. |

### Remediation

| Action | Operation | Description |
| --- | --- | --- |
| [List Vulnerability Remediations](actions/list-vulnerability-remediations.md) | read | Retrieves vulnerability remediation history from Action1. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [List Reports](actions/list-reports.md) | read | Retrieves all enterprise reports from Action1. |

### Report Row

| Action | Operation | Description |
| --- | --- | --- |
| [Get Report Rows](actions/get-report-rows.md) | read | Retrieves report rows from Action1 for a report. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search](actions/search.md) | read | Finds Action1 objects in an organization by query. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User Settings](actions/get-current-user-settings.md) | read | Retrieves current user settings from Action1. |

### Vulnerability

| Action | Operation | Description |
| --- | --- | --- |
| [Get Vulnerability](actions/get-vulnerability.md) | read | Retrieves vulnerability details from Action1 by CVE ID. |
| [List Vulnerabilities](actions/list-vulnerabilities.md) | read | Retrieves vulnerabilities from Action1 for an organization. |

### Vulnerability Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [List Vulnerability Endpoints](actions/list-vulnerability-endpoints.md) | read | Retrieves endpoints affected by a vulnerability in Action1. |

