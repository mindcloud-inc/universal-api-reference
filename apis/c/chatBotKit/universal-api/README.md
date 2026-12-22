# <img src="https://images.mindcloud.co/apps/icons/chat-bot-kit_1774977510131.png" alt="ChatBotKit logo" width="28" height="28"> ChatBotKit: Universal API

Build, manage, and deploy AI agents, datasets, and conversations

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/chatBotKit/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://chatbotkit.com
- **Vendor API docs:** https://chatbotkit.com/manuals/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Bots](actions/list-bots.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatBotKit/actions/list-bots/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Bot

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bot](actions/create-bot.md) | create |  |
| [Delete Bot](actions/delete-bot.md) | delete |  |
| [Fetch Bot](actions/fetch-bot.md) | read |  |
| [List Bots](actions/list-bots.md) | read |  |
| [Update Bot](actions/update-bot.md) | update |  |

### Bot Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bot Session](actions/create-bot-session.md) | create |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create |  |
| [Delete Contact](actions/delete-contact.md) | delete |  |
| [Ensure Contact Existence](actions/ensure-contact-existence.md) | create |  |
| [Fetch Contact](actions/fetch-contact.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |
| [Update Contact](actions/update-contact.md) | update |  |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Complete Conversation Interaction](actions/complete-conversation-interaction.md) | create |  |
| [Create Conversation](actions/create-conversation.md) | create |  |
| [Delete Conversation](actions/delete-conversation.md) | delete |  |
| [Fetch Conversation](actions/fetch-conversation.md) | read |  |
| [List Conversations](actions/list-conversations.md) | read |  |
| [Update Conversation](actions/update-conversation.md) | update |  |

### Conversation Completion

| Action | Operation | Description |
| --- | --- | --- |
| [Dispatch Stateful Completion](actions/dispatch-stateful-completion.md) | create |  |

### Conversation Message

| Action | Operation | Description |
| --- | --- | --- |
| [Create Conversation Message](actions/create-conversation-message.md) | create |  |
| [Delete Conversation Message](actions/delete-conversation-message.md) | delete |  |
| [Fetch Conversation Message](actions/fetch-conversation-message.md) | read |  |
| [List Conversation Messages](actions/list-conversation-messages.md) | read |  |
| [Send Conversation Message](actions/send-conversation-message.md) | create |  |
| [Update Conversation Message](actions/update-conversation-message.md) | update |  |

### Conversation Response

| Action | Operation | Description |
| --- | --- | --- |
| [Receive AI Response](actions/receive-ai-response.md) | create |  |

### Dataset

| Action | Operation | Description |
| --- | --- | --- |
| [Create Dataset](actions/create-dataset.md) | create |  |
| [Delete Dataset](actions/delete-dataset.md) | delete |  |
| [List Datasets](actions/list-datasets.md) | read |  |
| [Retrieve Dataset](actions/retrieve-dataset.md) | read |  |
| [Update Dataset](actions/update-dataset.md) | update |  |

### Dataset Record

| Action | Operation | Description |
| --- | --- | --- |
| [Create Dataset Record](actions/create-dataset-record.md) | create |  |
| [Delete Dataset Record](actions/delete-dataset-record.md) | delete |  |
| [Fetch Dataset Record](actions/fetch-dataset-record.md) | read |  |
| [List Dataset Records](actions/list-dataset-records.md) | read |  |
| [Search Dataset](actions/search-dataset.md) | read |  |
| [Update Dataset Record](actions/update-dataset-record.md) | update |  |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [List Files](actions/list-files.md) | read |  |
| [Retrieve File Details](actions/retrieve-file-details.md) | read |  |
| [Upload File Content](actions/upload-file-content.md) | update |  |

