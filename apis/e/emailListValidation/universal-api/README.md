# <img src="https://images.mindcloud.co/apps/icons/2023-07-31_1776264581982.png" alt="Email List Validation logo" width="28" height="28"> Email List Validation: Universal API

Email List Validation verifies email addresses and returns deliverability results for list hygiene and signup validation workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/emailListValidation/latest
- **Category:** Marketing
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.emaillistvalidation.com/
- **Vendor API docs:** https://help.emaillistvalidation.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Verify Email Address](actions/verify-email-address.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emailListValidation/actions/verify-email-address/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "test@example.com"
  }
}'
```

## Actions (1)

### Email Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Email Address](actions/verify-email-address.md) | read |  |

