# <img src="https://images.mindcloud.co/apps/icons/mailbox-validator_1775657980814.png" alt="MailboxValidator logo" width="28" height="28"> MailboxValidator: Universal API

Validate email addresses and detect disposable or free providers

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mailboxValidator/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.mailboxvalidator.com/
- **Vendor API docs:** https://www.mailboxvalidator.com/web-service

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check Free Email Provider](actions/check-free-email-provider.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailboxValidator/actions/check-free-email-provider/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com"
  }
}'
```

## Actions (3)

### Email Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Check Disposable Email](actions/check-disposable-email.md) | read |  |
| [Check Free Email Provider](actions/check-free-email-provider.md) | read |  |
| [Validate Email Address](actions/validate-email-address.md) | read |  |

