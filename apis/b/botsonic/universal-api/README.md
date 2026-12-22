# <img src="https://images.mindcloud.co/apps/icons/botsonic_1776872857222.png" alt="Botsonic logo" width="28" height="28"> Botsonic: Universal API

Botsonic is Writesonic's AI chatbot platform for generating bot responses and managing chatbot knowledge, conversations, FAQs, starter questions, and bots through REST APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/botsonic/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://writesonic.com/botsonic
- **Vendor API docs:** https://docs.botsonic.com/docs/rest-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List FAQs](actions/list-faqs.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/botsonic/actions/list-faqs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (23)

### Bot

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bot](actions/create-bot.md) | create | Creates a new bot in Botsonic. |
| [Delete Bot](actions/delete-bot.md) | delete | Deletes an existing bot from Botsonic. |
| [Get Bot](actions/get-bot.md) | read | Retrieves a specific bot from Botsonic. |
| [List Bots](actions/list-bots.md) | read | Retrieves all bots in Botsonic. |

### Bot Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bot API Key](actions/get-bot-api-key.md) | read | Retrieves a bot API key from Botsonic. |

### Bot Data

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Upload URLs](actions/bulk-upload-urls.md) | create | Uploads multiple URLs as bot data in Botsonic. |
| [Delete Bot Data](actions/delete-bot-data.md) | delete | Deletes existing bot data from Botsonic. |
| [List Bot Data](actions/list-bot-data.md) | read | Retrieves bot data from Botsonic. |

### Bot Data File

| Action | Operation | Description |
| --- | --- | --- |
| [Upload File](actions/upload-file.md) | create | Uploads a file as bot data in Botsonic. |

### Bot Data Text

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Text](actions/upload-text.md) | create | Uploads text as bot data in Botsonic. |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [End Chat](actions/end-chat.md) | update | Ends a chat conversation in Botsonic. |
| [Get Conversation](actions/get-conversation.md) | read | Retrieves a specific conversation from Botsonic. |
| [List Conversations](actions/list-conversations.md) | read | Retrieves all bot conversations from Botsonic. |

### Faq

| Action | Operation | Description |
| --- | --- | --- |
| [Create FAQ](actions/create-faq.md) | create | Creates a new FAQ in Botsonic. |
| [Delete FAQ](actions/delete-faq.md) | delete | Deletes an existing FAQ from Botsonic. |
| [List FAQs](actions/list-faqs.md) | read | Retrieves all FAQs from a Botsonic bot. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Business Response](actions/generate-business-response.md) | create | Generates a business chatbot response in Botsonic. |
| [Generate Response](actions/generate-response.md) | create | Generates a chatbot response in Botsonic. |

### Starter Preset

| Action | Operation | Description |
| --- | --- | --- |
| [List Starter Presets](actions/list-starter-presets.md) | read | Retrieves all starter presets from Botsonic. |

### Starter Question

| Action | Operation | Description |
| --- | --- | --- |
| [Create Starter Question](actions/create-starter-question.md) | create | Creates a new starter question in Botsonic. |
| [Delete Starter Question](actions/delete-starter-question.md) | delete | Deletes an existing starter question from Botsonic. |
| [List Starter Questions](actions/list-starter-questions.md) | read | Retrieves all starter questions from Botsonic. |
| [Update Starter Question](actions/update-starter-question.md) | update | Updates an existing starter question in Botsonic. |

