# <img src="https://images.mindcloud.co/apps/icons/mailcheck-icon_1775584690193.png" alt="Mailcheck logo" width="28" height="28"> Mailcheck: Universal API

Verify email deliverability, run bulk email checks, analyze email authenticity, rotate MailCheck API keys, and inspect MailCheck account usage from the MailCheck API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mailcheck/latest
- **Category:** Communication / Email Communications
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://mailcheck.dev
- **Vendor API docs:** https://api.mailcheck.dev/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailcheck/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read |  |

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Rotate API Key](actions/rotate-api-key.md) | update |  |

### Authenticity Analysis

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Email Authenticity](actions/verify-email-authenticity.md) | create |  |
| [Verify Raw Email Authenticity](actions/verify-raw-email-authenticity.md) | create |  |

### Bulk Verification Result

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Verify Emails](actions/bulk-verify-emails.md) | create |  |

### Email Verification Result

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Email](actions/verify-email.md) | create |  |

