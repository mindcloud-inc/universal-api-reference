# <img src="https://images.mindcloud.co/apps/icons/output-onlinepngtools_1776172809634.png" alt="CodeQR - Link and QR Analytics logo" width="28" height="28"> CodeQR - Link and QR Analytics: Universal API

Create, manage, and analyze QR codes, links, and domains

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/codeQRLinkAndQRAnalytics/latest
- **Category:** Marketing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://codeqr.io
- **Vendor API docs:** https://docs.codeqr.io/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/codeQRLinkAndQRAnalytics/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Analytics](actions/retrieve-analytics.md) | read | Retrieves analytics from CodeQR. |

### Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Create Domain](actions/create-domain.md) | create | Creates a domain in CodeQR. |
| [Delete Domain](actions/delete-domain.md) | delete | Deletes a domain from CodeQR. |
| [List Domains](actions/list-domains.md) | read | Retrieves domains from CodeQR. |
| [Update Domain](actions/update-domain.md) | update | Updates a domain in CodeQR. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Events](actions/list-events.md) | read | Retrieves events from CodeQR. |

### Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Link](actions/create-link.md) | create | Creates a link in CodeQR. |
| [Delete Link](actions/delete-link.md) | delete | Deletes a link from CodeQR. |
| [Get Link](actions/get-link.md) | read | Retrieves a link from CodeQR. |
| [List Links](actions/list-links.md) | read | Retrieves links from CodeQR. |
| [Update Link](actions/update-link.md) | update | Updates a link in CodeQR. |
| [Upsert Link](actions/upsert-link.md) | update | Updates or creates a link in CodeQR. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a project from CodeQR. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from CodeQR. |

### Qrcode

| Action | Operation | Description |
| --- | --- | --- |
| [Create QR Code](actions/create-qr-code.md) | create | Creates a QR code in CodeQR. |
| [Delete QR Code](actions/delete-qr-code.md) | delete | Deletes a QR code from CodeQR. |
| [Get QR Code](actions/get-qr-code.md) | read | Retrieves a QR code from CodeQR. |
| [List QR Codes](actions/list-qr-codes.md) | read | Retrieves QR codes from CodeQR. |
| [Update QR Code](actions/update-qr-code.md) | update | Updates a QR code in CodeQR. |
| [Upsert QR Code](actions/upsert-qr-code.md) | update | Updates or creates a QR code in CodeQR. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a tag in CodeQR. |
| [Delete Tag](actions/delete-tag.md) | delete | Deletes a tag from CodeQR. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from CodeQR. |
| [Update Tag](actions/update-tag.md) | update | Updates a tag in CodeQR. |

