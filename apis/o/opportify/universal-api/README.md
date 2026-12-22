# <img src="https://images.mindcloud.co/apps/icons/favicon-www-opportify-ai-48x48_1776885315475.png" alt="Opportify logo" width="28" height="28"> Opportify: Universal API

Analyze emails and IPs for fraud and deliverability insights

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/opportify/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://opportify.ai
- **Vendor API docs:** https://www.opportify.ai/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Analyze Email](actions/analyze-email.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/opportify/actions/analyze-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com"
  }
}'
```

## Actions (10)

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [Analyze Email](actions/analyze-email.md) | read | Analyzes an email address in Opportify for deliverability and risk. |

### Email Batch Export Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Email Batch Export](actions/create-email-batch-export.md) | create | Creates an export job for email batch results in Opportify. |
| [Get Email Batch Export Status](actions/get-email-batch-export-status.md) | read | Retrieves the status of an email batch export job in Opportify. |

### Email Batch Job

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Analyze Emails](actions/batch-analyze-emails.md) | create | Creates an asynchronous email analysis job in Opportify. |
| [Get Email Batch Status](actions/get-email-batch-status.md) | read | Retrieves the status of an email batch job in Opportify. |

### Ip Address

| Action | Operation | Description |
| --- | --- | --- |
| [Analyze IP](actions/analyze-ip.md) | read | Analyzes an IP address in Opportify for risk and geolocation. |

### Ip Batch Export Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create IP Batch Export](actions/create-ip-batch-export.md) | create | Creates an export job for IP batch results in Opportify. |
| [Get IP Batch Export Status](actions/get-ip-batch-export-status.md) | read | Retrieves the status of an IP batch export job in Opportify. |

### Ip Batch Job

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Analyze IPs](actions/batch-analyze-ips.md) | create | Creates an asynchronous IP analysis job in Opportify. |
| [Get IP Batch Status](actions/get-ip-batch-status.md) | read | Retrieves the status of an IP batch job in Opportify. |

