# <img src="https://images.mindcloud.co/apps/icons/chat-bot_1782742282032.png" alt="ChatBot logo" width="28" height="28"> ChatBot: Universal API

Manage ChatBot stories, users, training, and conversation data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/chatBot/latest
- **Category:** Support / Contact Center
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.chatbot.com
- **Vendor API docs:** https://www.chatbot.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Stories](actions/list-stories.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatBot/actions/list-stories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Chat

| Action | Operation | Description |
| --- | --- | --- |
| [Get Chat](actions/get-chat.md) | read | Retrieves chat details from ChatBot API. |
| [List Chats](actions/list-chats.md) | read | Retrieves chat records from ChatBot API. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Conversations Report](actions/get-conversations-report.md) | read | Retrieves conversations report data from ChatBot API. |

### Segment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Segment](actions/create-segment.md) | create | Creates a new user segment in ChatBot. |
| [List Segments](actions/list-segments.md) | read | Retrieves segment records from ChatBot API. |

### Story

| Action | Operation | Description |
| --- | --- | --- |
| [Create Story](actions/create-story.md) | create | Creates a new story in ChatBot API. |
| [Get Story](actions/get-story.md) | read | Retrieves chatbot story details from ChatBot API. |
| [List Stories](actions/list-stories.md) | read | Retrieves chatbot story records from ChatBot API. |
| [Update Story](actions/update-story.md) | update | Updates an existing story in ChatBot API. |

### Training Phrase

| Action | Operation | Description |
| --- | --- | --- |
| [List Phrases](actions/list-phrases.md) | read | Retrieves training phrase records from ChatBot API. |
| [Train Phrases](actions/train-phrases.md) | update | Trains existing phrases in the ChatBot model. |
| [Train with Custom Text](actions/train-with-custom-text.md) | update | Trains ChatBot with custom text input. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Add segments to User](actions/add-segments-to-user.md) | update | Adds segments to an existing ChatBot user. |
| [Ban or Unban User](actions/ban-or-unban-user.md) | update | Updates the ban status of a ChatBot user. |
| [Create User](actions/create-user.md) | create | Creates a new user in ChatBot API. |
| [Export Users](actions/export-users.md) | read | Exports user records from ChatBot API. |
| [Get User](actions/get-user.md) | read | Retrieves user details from ChatBot API. |
| [List Users](actions/list-users.md) | read | Retrieves user records from ChatBot API. |
| [Update User](actions/update-user.md) | update | Updates an existing user in ChatBot API. |
| [Update User Segments](actions/update-user-segments.md) | update | Updates segments for an existing ChatBot user. |

### User Entity

| Action | Operation | Description |
| --- | --- | --- |
| [Create User Entity](actions/create-user-entity.md) | create | Creates a new user entity in ChatBot. |
| [Get User Entity](actions/get-user-entity.md) | read | Retrieves user entity details from ChatBot API. |
| [List User Entities](actions/list-user-entities.md) | read | Retrieves user entity records from ChatBot API. |
| [Update User Entity](actions/update-user-entity.md) | update | Updates an existing user entity in ChatBot. |

