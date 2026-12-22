# <img src="https://images.mindcloud.co/apps/icons/favicon-app-tellephant-com-48x48_1777046544286.png" alt="Tellephant logo" width="28" height="28"> Tellephant: Universal API

Tellephant provides WhatsApp messaging, OTP, contact tagging, unsubscribe, log, and webhook management APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tellephant/latest
- **Category:** Communication / Team Messaging
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.tellephant.com
- **Vendor API docs:** https://app.tellephant.com/api-documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List incoming logs](actions/list-incoming-logs.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tellephant/actions/list-incoming-logs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "startDate": "24-04-2026",
    "endDate": "24-04-2026"
  }
}'
```

## Actions (15)

### Contact Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Get contact tags](actions/get-contact-tags.md) | read | Retrieves tags for a Tellephant contact. |
| [Update contact tags](actions/update-contact-tags.md) | update | Updates tags for WhatsApp contacts in Tellephant. |

### Incoming Log

| Action | Operation | Description |
| --- | --- | --- |
| [List incoming logs](actions/list-incoming-logs.md) | read | Retrieves incoming message logs from Tellephant. |

### Message History

| Action | Operation | Description |
| --- | --- | --- |
| [Get message history](actions/get-message-history.md) | read | Retrieves delivery history for a message in Tellephant. |

### Otp

| Action | Operation | Description |
| --- | --- | --- |
| [Send OTP](actions/send-otp.md) | create | Sends an OTP message through Tellephant. |

### Otp Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate OTP](actions/validate-otp.md) | read | Validates an OTP code in Tellephant. |

### Outgoing Log

| Action | Operation | Description |
| --- | --- | --- |
| [List outgoing logs](actions/list-outgoing-logs.md) | read | Retrieves outgoing message logs from Tellephant. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create tags](actions/create-tags.md) | create | Creates tags for contacts in Tellephant. |

### Template Log

| Action | Operation | Description |
| --- | --- | --- |
| [List template logs](actions/list-template-logs.md) | read | Retrieves template message logs from Tellephant. |

### Unsubscribe Status

| Action | Operation | Description |
| --- | --- | --- |
| [Update unsubscribe status](actions/update-unsubscribe-status.md) | update | Updates contact subscription status in Tellephant. |

### Unsubscribed Contact

| Action | Operation | Description |
| --- | --- | --- |
| [List unsubscribed contacts](actions/list-unsubscribed-contacts.md) | read | Retrieves contacts by subscription status from Tellephant. |

### Webhook Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [Get webhooks](actions/get-webhooks.md) | read | Retrieves current webhook settings from Tellephant. |
| [Update webhook](actions/update-webhook.md) | update | Updates a webhook configuration in Tellephant. |

### Whatsapp Session Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send WhatsApp session message](actions/send-whats-app-session-message.md) | create | Sends a WhatsApp session message through Tellephant. |

### Whatsapp Template Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send WhatsApp template message](actions/send-whats-app-template-message.md) | create | Sends a WhatsApp template message through Tellephant. |

