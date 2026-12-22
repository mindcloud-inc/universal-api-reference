# <img src="https://images.mindcloud.co/apps/icons/leadberry_1775150476225.png" alt="Leadberry logo" width="28" height="28"> Leadberry: Universal API

Identify website visitors, capture leads, and sync them to sales tools

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/leadberry/latest
- **Category:** Marketing
- **Actions:** 36
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.leadberry.com
- **Vendor API docs:** https://www.leadberry.com/integrations

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Websites](actions/list-websites.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadberry/actions/list-websites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (36)

### Alert Setting

| Action | Operation | Description |
| --- | --- | --- |
| [Create Alert Setting](actions/create-alert-setting.md) | create |  |
| [Remove Alert Setting](actions/remove-alert-setting.md) | delete |  |
| [Update Alert Setting](actions/update-alert-setting.md) | update |  |

### Crawler Site Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Crawler Site Results](actions/get-crawler-site-results.md) | read |  |

### Crm Additional Info

| Action | Operation | Description |
| --- | --- | --- |
| [Get CRM Additional Info](actions/get-crm-additional-info.md) | read |  |

### Crm Connection

| Action | Operation | Description |
| --- | --- | --- |
| [Remove CRM Connection](actions/remove-crm-connection.md) | delete |  |

### Crm Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Add Lead To CRM](actions/add-lead-to-crm.md) | create |  |

### Dashboard Csv Export

| Action | Operation | Description |
| --- | --- | --- |
| [Export Dashboard CSV](actions/export-dashboard-csv.md) | read |  |

### Email Address Download

| Action | Operation | Description |
| --- | --- | --- |
| [Download Email Addresses](actions/download-email-addresses.md) | read |  |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [List Leads](actions/list-leads.md) | read |  |

### Lead Csv Export

| Action | Operation | Description |
| --- | --- | --- |
| [Export Leads CSV](actions/export-leads-csv.md) | read |  |

### Lead Email

| Action | Operation | Description |
| --- | --- | --- |
| [Send Lead Email](actions/send-lead-email.md) | create |  |

### Lead Estimate

| Action | Operation | Description |
| --- | --- | --- |
| [Estimate Leads For All Website Profile Combinations](actions/estimate-leads-for-all-website-profile-combinations.md) | read |  |
| [Estimate Number Of Leads](actions/estimate-number-of-leads.md) | read |  |

### Lead Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lead Note](actions/create-lead-note.md) | create |  |
| [Remove Lead Note](actions/remove-lead-note.md) | delete |  |

### Lead Score Level

| Action | Operation | Description |
| --- | --- | --- |
| [Change Lead Score Level](actions/change-lead-score-level.md) | update |  |

### Pabbly Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Request Pabbly API Key](actions/request-pabbly-api-key.md) | create |  |

### Pabbly Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Remove Pabbly Webhook](actions/remove-pabbly-webhook.md) | delete |  |
| [Save Pabbly Webhook](actions/save-pabbly-webhook.md) | create |  |

### Pabbly Webhook Test

| Action | Operation | Description |
| --- | --- | --- |
| [Test Pabbly Webhook](actions/test-pabbly-webhook.md) | read |  |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [List Added Profiles](actions/list-added-profiles.md) | read |  |
| [Search Profiles](actions/search-profiles.md) | read |  |

### Similar Company

| Action | Operation | Description |
| --- | --- | --- |
| [Search Similar Companies](actions/search-similar-companies.md) | read |  |

### Similar Lead Details

| Action | Operation | Description |
| --- | --- | --- |
| [Get Similar Lead Details](actions/get-similar-lead-details.md) | read |  |

### Slack View

| Action | Operation | Description |
| --- | --- | --- |
| [Save Slack View](actions/save-slack-view.md) | create |  |

### Tracking Install Check

| Action | Operation | Description |
| --- | --- | --- |
| [Check Tracking Install](actions/check-tracking-install.md) | read |  |

### Tracking Website

| Action | Operation | Description |
| --- | --- | --- |
| [Add Tracking Website](actions/add-tracking-website.md) | create |  |

### Url Check

| Action | Operation | Description |
| --- | --- | --- |
| [Check URL Exists](actions/check-url-exists.md) | read |  |

### User Setting

| Action | Operation | Description |
| --- | --- | --- |
| [Update User Settings](actions/update-user-settings.md) | update |  |

### User Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Settings](actions/get-user-settings.md) | read |  |

### Website

| Action | Operation | Description |
| --- | --- | --- |
| [Disable Website](actions/disable-website.md) | update |  |
| [List Websites](actions/list-websites.md) | read |  |
| [Whitelist Website](actions/whitelist-website.md) | update |  |

### Zapier Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Request Zapier API Key](actions/request-zapier-api-key.md) | create |  |

### Zoho Grant Code

| Action | Operation | Description |
| --- | --- | --- |
| [Request Zoho Grant Code](actions/request-zoho-grant-code.md) | create |  |

