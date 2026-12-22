# <img src="https://images.mindcloud.co/apps/icons/byteplant-email-validator_1774036092048.png" alt="Byteplant Email Validator logo" width="28" height="28"> Byteplant Email Validator: Universal API

Validate email addresses and detect disposable, fake, and mistyped emails

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/byteplantEmailValidator/latest
- **Category:** Communication / Email Communications
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.byteplant.com/email-validator/
- **Vendor API docs:** https://www.byteplant.com/email-validator/api.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Verify Email Address](actions/verify-email-address.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/byteplantEmailValidator/actions/verify-email-address/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "emailAddress": "name@example.com"
  }
}'
```

## Actions (2)

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Email Address](actions/verify-email-address.md) | read | Retrieves email deliverability details from Byteplant Email Validator. |

### Validation Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bulk Email Validation Task](actions/create-bulk-email-validation-task.md) | create | Creates a bulk email validation task in Byteplant Email Validator. |

