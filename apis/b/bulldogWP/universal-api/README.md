# <img src="https://images.mindcloud.co/apps/icons/bulldog-wp_1776794755404.png" alt="Bulldog-WP logo" width="28" height="28"> Bulldog-WP: Universal API

Bulldog-WP is a WhatsApp inbox and automation platform API for managing messages, devices, contacts, campaigns, files, templates, and chat operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bulldogWP/latest
- **Category:** Support / Contact Center
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.bulldog-wp.co.il/
- **Vendor API docs:** https://console.bulldog-wp.co.il/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get session health](actions/device-health.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bulldogWP/actions/device-health/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "deviceId": "string"
  }
}'
```

## Actions (30)

### Analytics Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get analytics](actions/get-analytics.md) | read | Retrieves analytics from Bulldog-WP. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Get campaign](actions/get-campaign.md) | read | Retrieves a campaign from Bulldog-WP. |
| [Get campaigns](actions/get-campaigns.md) | read | Retrieves campaigns from Bulldog-WP. |

### Chat

| Action | Operation | Description |
| --- | --- | --- |
| [Get chat by WID](actions/get-device-chat-details.md) | read | Retrieves a chat from Bulldog-WP. |
| [Search chats](actions/get-device-chats.md) | read | Finds chats in Bulldog-WP. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [List campaign contacts](actions/get-campaign-contacts.md) | read | Retrieves campaign contacts from Bulldog-WP. |
| [Get contact](actions/get-device-contact-details.md) | read | Retrieves a contact from Bulldog-WP. |
| [List contacts](actions/get-device-contacts.md) | read | Retrieves contacts from Bulldog-WP. |

### Device

| Action | Operation | Description |
| --- | --- | --- |
| [Get number by ID](actions/get-device-by-id.md) | read | Retrieves a phone number from Bulldog-WP. |
| [Get numbers](actions/get-devices.md) | read | Retrieves phone numbers from Bulldog-WP. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Download file content](actions/download-file.md) | read | Downloads file content from Bulldog-WP. |
| [Get inbound file details](actions/get-device-file-details.md) | read | Retrieves inbound file details from Bulldog-WP. |
| [Search inbound files](actions/get-device-files.md) | read | Finds inbound files in Bulldog-WP. |
| [Get file information](actions/get-file.md) | read | Retrieves file details from Bulldog-WP. |
| [Preview image](actions/preview-file.md) | read | Retrieves an image preview from Bulldog-WP. |
| [Search files](actions/search-files.md) | read | Finds files in Bulldog-WP. |

### Label

| Action | Operation | Description |
| --- | --- | --- |
| [List labels](actions/get-labels.md) | read | Retrieves labels from Bulldog-WP. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Search chat messages](actions/get-chat-messages.md) | read | Finds chat messages in Bulldog-WP. |
| [Get message details](actions/get-device-message-details.md) | read | Retrieves message details from Bulldog-WP. |
| [Get message by ID](actions/get-message.md) | read | Retrieves a message from Bulldog-WP. |
| [Search messages](actions/search-messages.md) | read | Finds messages in Bulldog-WP. |

### Phone Number

| Action | Operation | Description |
| --- | --- | --- |
| [Check number exists](actions/number-exists.md) | read | Checks whether phone numbers exist in Bulldog-WP. |
| [Validate numbers](actions/validate-numbers.md) | read | Validates phone numbers in Bulldog-WP. |

### Price

| Action | Operation | Description |
| --- | --- | --- |
| [Get messaging prices](actions/get-waba-prices.md) | read | Retrieves messaging prices from Bulldog-WP. |

### Session Health

| Action | Operation | Description |
| --- | --- | --- |
| [Get session health](actions/device-health.md) | read | Retrieves session health from Bulldog-WP. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [List templates](actions/get-templates.md) | read | Retrieves templates from Bulldog-WP. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get users](actions/get-team-users.md) | read | Retrieves users from Bulldog-WP. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Get webhook details](actions/get-webhook.md) | read | Retrieves a webhook from Bulldog-WP. |
| [Get webhooks](actions/get-webhooks.md) | read | Retrieves webhooks from Bulldog-WP. |

### Webhook Log

| Action | Operation | Description |
| --- | --- | --- |
| [Get webhook logs](actions/get-webhook-logs.md) | read | Retrieves webhook logs from Bulldog-WP. |

