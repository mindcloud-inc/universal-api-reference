# <img src="https://images.mindcloud.co/apps/icons/boomlify_1780952365110.png" alt="Boomlify logo" width="28" height="28"> Boomlify: Universal API

Boomlify provides temporary email inboxes and API access for creating disposable email addresses, reading messages, managing dashboard inboxes, and checking account usage.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/boomlify/latest
- **Category:** Communication / Email Communications
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://boomlify.com/
- **Vendor API docs:** https://boomlify.com/en/temp-mail-api-docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Info](actions/get-account-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/boomlify/actions/get-account-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Account Credits

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Credits](actions/get-account-credits.md) | read | Retrieves credit balance and usage information from Boomlify. |

### Account Info

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Info](actions/get-account-info.md) | read | Retrieves account information from Boomlify. |

### Account Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Usage](actions/get-account-usage.md) | read | Retrieves API usage statistics from Boomlify. |

### Dashboard Email

| Action | Operation | Description |
| --- | --- | --- |
| [Create Dashboard Email](actions/create-dashboard-email.md) | create | Creates a new dashboard email in Boomlify. |
| [Get Dashboard Email](actions/get-dashboard-email.md) | read | Retrieves details for a dashboard email from Boomlify. |
| [List Dashboard Emails](actions/list-dashboard-emails.md) | read | Retrieves dashboard-created and API emails from Boomlify. |

### Dashboard Message

| Action | Operation | Description |
| --- | --- | --- |
| [Get Dashboard Email Messages](actions/get-dashboard-email-messages.md) | read | Retrieves received messages for a dashboard email in Boomlify. |

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [Create Email](actions/create-email.md) | create | Creates a new temporary email address in Boomlify. |
| [Delete Email](actions/delete-email.md) | delete | Deletes an existing email from Boomlify. |
| [Get Email](actions/get-email.md) | read | Retrieves details for a temporary email from Boomlify. |
| [List Emails](actions/list-emails.md) | read | Retrieves active temporary emails from Boomlify. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Get Email Messages](actions/get-email-messages.md) | read | Retrieves messages for a temporary email in Boomlify. |

### Telegram Forwarding

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Enable Dashboard Telegram Forwarding](actions/bulk-enable-dashboard-telegram-forwarding.md) | update | Bulk enables Telegram forwarding for owned mailboxes in Boomlify. |
| [Get Dashboard Telegram Forwarding](actions/get-dashboard-telegram-forwarding.md) | read | Retrieves Telegram forwarding status for an owned mailbox in Boomlify. |
| [Update Dashboard Telegram Forwarding](actions/update-dashboard-telegram-forwarding.md) | update | Updates Telegram forwarding for an owned mailbox in Boomlify. |

