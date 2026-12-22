# <img src="https://images.mindcloud.co/apps/icons/reply-cx_1775665196621.png" alt="ReplyCX logo" width="28" height="28"> ReplyCX: Universal API

Manage live chat, bots, tickets, and omnichannel customer conversations

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/replyCX/latest
- **Category:** Support / Ticketing
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://reply.cx
- **Vendor API docs:** https://help.reply.cx/integrations/public-apis

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Bots](actions/list-bots.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/replyCX/actions/list-bots/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Bot

| Action | Operation | Description |
| --- | --- | --- |
| [List Bots](actions/list-bots.md) | read |  |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Change Conversation Assignee](actions/change-conversation-assignee.md) | update |  |
| [Close Conversation](actions/close-conversation.md) | update |  |
| [Create Conversation](actions/create-conversation.md) | create |  |
| [Update Conversation Variables](actions/update-conversation-variables.md) | update |  |

### Data Source

| Action | Operation | Description |
| --- | --- | --- |
| [Get Data Source Training Status](actions/get-data-source-training-status.md) | read |  |

### Knowledge Base Source

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Knowledge Base File Source](actions/upload-knowledge-base-file-source.md) | create |  |
| [Upload Knowledge Base Text Source](actions/upload-knowledge-base-text-source.md) | create |  |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send File Reply To Conversation](actions/send-file-reply-to-conversation.md) | create |  |
| [Send Template Reply To Conversation](actions/send-template-reply-to-conversation.md) | create |  |
| [Send Text Reply To Conversation](actions/send-text-reply-to-conversation.md) | create |  |
| [Send Voice Reply To Conversation](actions/send-voice-reply-to-conversation.md) | create |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Set Events Webhook](actions/set-events-webhook.md) | update |  |

