# <img src="https://images.mindcloud.co/apps/icons/bulk-sms-envelope-01-1_1777324483808.png" alt="BulkSMS logo" width="28" height="28"> BulkSMS: Universal API

BulkSMS.com provides a JSON REST API for sending and receiving SMS messages, managing message webhooks and blocked numbers, viewing account profile information, transferring credits, and preparing SMS attachment uploads.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bulkSMS/latest
- **Category:** Support / Contact Center
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.bulksms.com/
- **Vendor API docs:** https://www.bulksms.com/developer/json/v1/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Profile](actions/get-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bulkSMS/actions/get-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Attachment Upload Url

| Action | Operation | Description |
| --- | --- | --- |
| [Create Attachment Upload URL](actions/create-attachment-upload-url.md) | create | Creates a signed BulkSMS attachment upload URL. |

### Blocked Number

| Action | Operation | Description |
| --- | --- | --- |
| [Create Blocked Numbers](actions/create-blocked-numbers.md) | create | Creates blocked phone numbers in BulkSMS. |
| [List Blocked Numbers](actions/list-blocked-numbers.md) | read | Retrieves blocked phone numbers from BulkSMS. |

### Credit Transfer

| Action | Operation | Description |
| --- | --- | --- |
| [Transfer Credits](actions/transfer-credits.md) | create | Transfers credits to another BulkSMS account. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Related Messages](actions/list-related-messages.md) | read | Retrieves received messages related to a sent BulkSMS message. |
| [Retrieve Messages](actions/retrieve-messages.md) | read | Retrieves sent or received messages from BulkSMS. |
| [Send Messages](actions/send-messages.md) | create | Sends one or more messages through BulkSMS. |
| [Show Message](actions/show-message.md) | read | Retrieves a message from BulkSMS by ID. |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Profile](actions/get-profile.md) | read | Retrieves your account profile from BulkSMS. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in BulkSMS. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from BulkSMS. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks configured for your BulkSMS account. |
| [Read Webhook](actions/read-webhook.md) | read | Retrieves a webhook from BulkSMS by ID. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in BulkSMS. |

