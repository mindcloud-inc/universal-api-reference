# <img src="https://images.mindcloud.co/apps/icons/gamalogic-icon_1776717803325.png" alt="Gamalogic logo" width="28" height="28"> Gamalogic: Universal API

Gamalogic provides REST APIs for real-time email verification, batch email validation, email discovery, and credit balance checks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/gamalogic/latest
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://gamalogic.com/
- **Vendor API docs:** https://docs.gamalogic.com/documentation/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Credit Balance](actions/get-credit-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gamalogic/actions/get-credit-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### API Keys

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credit Balance](actions/get-credit-balance.md) | read |  |

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Download Batch Result](actions/download-batch-result.md) | read |  |
| [Find Email](actions/find-email.md) | read |  |
| [Verify Email](actions/verify-email.md) | read |  |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Batch Status](actions/get-batch-status.md) | read |  |
| [Verify Batch Emails](actions/verify-batch-emails.md) | create |  |

