# <img src="https://images.mindcloud.co/apps/icons/images-3_1773420786631.png" alt="TimelinesAI logo" width="28" height="28"> TimelinesAI: Universal API

TimelinesAI: Manage WhatsApp chats, messages, files, labels, teammates, and webhooks from a shared inbox and automation workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/timelinesAI/latest
- **Category:** Communication / Team Messaging
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://timelines.ai/
- **Vendor API docs:** https://timelinesai.mintlify.app/public-api-reference/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List WhatsApp Accounts](actions/list-whatsapp-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timelinesAI/actions/list-whatsapp-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (28)

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Chat](actions/get-chat.md) | read | Retrieves details for a TimelinesAI chat. |
| [List Chats](actions/list-chats.md) | read | Retrieves chats from your TimelinesAI workspace. |
| [Update Chat](actions/update-chat.md) | update | Updates an existing chat in TimelinesAI. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Get File](actions/get-file.md) | read | Retrieves details for an uploaded TimelinesAI file. |
| [List Files](actions/list-files.md) | read | Retrieves uploaded files from your TimelinesAI workspace. |
| [Upload File by Form](actions/upload-file-by-form.md) | create | Creates a TimelinesAI file from multipart form data. |
| [Upload File by URL](actions/upload-file-by-url.md) | create | Creates a TimelinesAI file from a public URL. |

### Labels

| Action | Operation | Description |
| --- | --- | --- |
| [Add Chat Labels](actions/add-chat-labels.md) | update | Adds labels to a specific TimelinesAI chat. |
| [List Chat Labels](actions/list-chat-labels.md) | read | Retrieves labels for a specific TimelinesAI chat. |
| [Replace Chat Labels](actions/replace-chat-labels.md) | update | Replaces all labels on a specific TimelinesAI chat. |

### Message Status Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Message Status History](actions/list-message-status-history.md) | read | Retrieves status history for a TimelinesAI message. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Message](actions/get-message.md) | read | Retrieves details for a TimelinesAI message. |
| [List Chat Messages](actions/list-chat-messages.md) | read | Retrieves messages from a specific TimelinesAI chat. |
| [Send Chat Message](actions/send-chat-message.md) | create | Creates a new message in an existing TimelinesAI chat. |
| [Send Message To Chat Name](actions/send-message-to-chat-name.md) | create | Creates a WhatsApp message in TimelinesAI by chat name. |
| [Send Message to JID](actions/send-message-to-jid.md) | create | Creates a WhatsApp message in TimelinesAI by JID. |
| [Send Message to Phone](actions/send-message-to-phone.md) | create | Creates a WhatsApp message in TimelinesAI by phone number. |
| [Send Voice Message To Chat](actions/send-voice-message-to-chat.md) | create | Creates a voice message in an existing TimelinesAI chat. |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Add Chat Note](actions/add-chat-note.md) | create | Creates a note on an existing TimelinesAI chat. |

### Reactions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Message Reactions](actions/get-message-reactions.md) | read | Retrieves reactions for a TimelinesAI message. |
| [Update Message Reactions](actions/update-message-reactions.md) | update | Updates reactions on an existing TimelinesAI message. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace Quotas](actions/get-workspace-quotas.md) | read | Retrieves workspace quotas and usage from TimelinesAI. |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspace Teammates](actions/list-workspace-teammates.md) | read | Retrieves teammates from your TimelinesAI workspace. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook subscription in TimelinesAI. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves details for a TimelinesAI webhook subscription. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhook subscriptions from your TimelinesAI workspace. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook subscription in TimelinesAI. |

### Whatsapp Account

| Action | Operation | Description |
| --- | --- | --- |
| [List WhatsApp Accounts](actions/list-whatsapp-accounts.md) | read | Retrieves WhatsApp accounts connected in TimelinesAI. |

