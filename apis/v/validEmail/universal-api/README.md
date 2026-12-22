# <img src="https://images.mindcloud.co/apps/icons/valid-email_1776343146966.png" alt="ValidEmail logo" width="28" height="28"> ValidEmail: Universal API

Validate email addresses in real time with the ValidEmail API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/validEmail/latest
- **Category:** Communication / Email Communications
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.validemail.net
- **Vendor API docs:** https://www.validemail.net/Docs/api-python

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Verify Email](actions/verify-email.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/validEmail/actions/verify-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "name@example.com"
  }
}'
```

## Actions (1)

### Email Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Email](actions/verify-email.md) | read | Verifies an email address with ValidEmail. |

