# <img src="https://images.mindcloud.co/apps/icons/captura-de-tela-2026-04-20-as-14_1776704753392.png" alt="Pabbly Email Verification logo" width="28" height="28"> Pabbly Email Verification: Universal API

Verify email addresses and inspect deliverability signals

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pabblyEmailVerification/latest
- **Category:** Marketing
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.pabbly.com/email-list-cleaning/
- **Vendor API docs:** https://apidocs.pabbly.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Verify Single Email](actions/verify-single-email.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pabblyEmailVerification/actions/verify-single-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "johnfabric@example.com"
  }
}'
```

## Actions (1)

### Email Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Single Email](actions/verify-single-email.md) | read |  |

