# <img src="https://images.mindcloud.co/apps/icons/jet-api_1774982910496.png" alt="JetAPI logo" width="28" height="28"> JetAPI: Universal API

Send messages and integrate WhatsApp, Telegram, Facebook, and Instagram

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/jetAPI/latest
- **Category:** Communication / Team Messaging
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://jetapi.io/
- **Vendor API docs:** https://docs.jetapi.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jetAPI/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves account details from JetAPI. |

### Bulk Delivery

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bulk Delivery](actions/create-bulk-delivery.md) | create | Creates a new bulk delivery in JetAPI. |

### Chat Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Update Chat Notes](actions/update-chat-notes.md) | update | Updates existing chat notes in JetAPI. |

### Chat Dialog

| Action | Operation | Description |
| --- | --- | --- |
| [Open Dialog By Phone](actions/open-dialog-by-phone.md) | read | Retrieves a chat dialog link from JetAPI by phone. |

### Chat Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Chat Link](actions/create-chat-link.md) | create | Creates a new chat link in JetAPI. |

### Chatter Session

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Chatter Session](actions/delete-chatter-session.md) | delete | Deletes chatter sessions from JetAPI. |

### Delivery

| Action | Operation | Description |
| --- | --- | --- |
| [Create Delivery](actions/create-delivery.md) | create | Creates a new message delivery in JetAPI. |
| [Get Delivery Status](actions/get-delivery-status.md) | read | Retrieves delivery status from JetAPI. |
| [Send File](actions/send-file.md) | create | Creates a new file delivery in JetAPI. |

### Operator

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup Phone Operator](actions/lookup-phone-operator.md) | read | Finds a phone operator in JetAPI by number. |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Developer Chat](actions/delete-developer-chat.md) | delete | Deletes developer chats from JetAPI. |
| [Open Developer Chat By Phone](actions/open-developer-chat-by-phone.md) | read | Retrieves a developer chat link from JetAPI by phone. |

### Utm Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Get UTM Tags](actions/get-utm-tags.md) | read | Retrieves UTM tags from JetAPI. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in JetAPI. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from JetAPI. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from JetAPI. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from JetAPI. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in JetAPI. |

