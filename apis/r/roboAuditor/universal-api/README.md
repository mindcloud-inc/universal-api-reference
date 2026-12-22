# <img src="https://images.mindcloud.co/apps/icons/roboauditor-logo-300x130_1775071692503.png" alt="RoboAuditor logo" width="28" height="28"> RoboAuditor: Universal API

Embeddable white-label SEO audit and lead generation platform that helps teams capture and manage website audit leads.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/roboAuditor/latest
- **Category:** Marketing
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://siteauditor.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check URL Exists](actions/check-url-exists.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/roboAuditor/actions/check-url-exists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "websiteUrl": "https://example.com"
  }
}'
```

## Actions (19)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Authenticate](actions/authenticate.md) | create |  |

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [List Integrations](actions/list-integrations.md) | read |  |
| [Update Conversion Tracking](actions/update-conversion-tracking.md) | update |  |

### Leads

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Domain Settings](actions/delete-domain-settings.md) | delete |  |
| [Export Leads](actions/export-leads.md) | read |  |
| [Get Domain Settings](actions/get-domain-settings.md) | read |  |
| [Get Lead Settings](actions/get-lead-settings.md) | read |  |
| [Get Lead Token](actions/get-lead-token.md) | read |  |
| [Import Leads](actions/import-leads.md) | create |  |
| [List Blocked Leads](actions/list-blocked-leads.md) | read |  |
| [List Leads](actions/list-leads.md) | read |  |
| [Update Domain Settings](actions/update-domain-settings.md) | update |  |
| [Update Lead Settings](actions/update-lead-settings.md) | update |  |
| [Validate Domain Settings](actions/validate-domain-settings.md) | read |  |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Check URL Exists](actions/check-url-exists.md) | read |  |
| [Generate Report](actions/generate-report.md) | create |  |
| [Get Report Settings](actions/get-report-settings.md) | read |  |
| [Reset Report Settings](actions/reset-report-settings.md) | update |  |
| [Update Report Settings](actions/update-report-settings.md) | update |  |

