# <img src="https://images.mindcloud.co/apps/icons/chatsistant-icon_1775657991171.png" alt="Chatsistant logo" width="28" height="28"> Chatsistant: Universal API

Chatsistant lets teams build AI chatbots, agents, sessions, messages, data sources, and source tags through a bearer-token REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/chatsistant/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 29
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://chatsistant.com
- **Vendor API docs:** https://docs.chatsistant.com/api-reference/api-key-setup

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Chatbots](actions/list-chatbots.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatsistant/actions/list-chatbots/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (29)

### Applications

| Action | Operation | Description |
| --- | --- | --- |
| [Create Chatbot](actions/create-chatbot.md) | create | Creates a new chatbot in Chatsistant. |
| [Delete Chatbot](actions/delete-chatbot.md) | delete | Deletes an existing chatbot from Chatsistant. |
| [Get Chatbot](actions/get-chatbot.md) | read | Retrieves chatbot details from Chatsistant. |
| [List Chatbots](actions/list-chatbots.md) | read | Retrieves chatbot records from Chatsistant. |
| [Update Chatbot](actions/update-chatbot.md) | update | Updates an existing chatbot in Chatsistant. |

### Data Sources

| Action | Operation | Description |
| --- | --- | --- |
| [Create QA Source](actions/create-qa-source.md) | create | Creates a new QA source in Chatsistant. |
| [Create URL Source](actions/create-url-source.md) | create | Creates a new URL source in Chatsistant. |
| [Delete Multiple Sources](actions/delete-multiple-sources.md) | delete | Deletes multiple sources from Chatsistant. |
| [Delete Source](actions/delete-source.md) | delete | Deletes an existing source from Chatsistant. |
| [List Sources](actions/list-sources.md) | read | Retrieves data source records from Chatsistant. |
| [Retrain Sources](actions/retrain-sources.md) | update | Retrains existing URL sources in Chatsistant. |
| [Update Source](actions/update-source.md) | update | Updates an existing source in Chatsistant. |
| [Upload File Source](actions/upload-file-source.md) | create | Creates a new file source in Chatsistant. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Create Message](actions/create-message.md) | create | Creates a new session message in Chatsistant. |
| [Delete Message](actions/delete-message.md) | delete | Deletes an existing message from Chatsistant. |
| [Delete Multiple Messages](actions/delete-multiple-messages.md) | delete | Deletes multiple messages from Chatsistant. |
| [List Messages](actions/list-messages.md) | read | Retrieves session message records from Chatsistant. |

### Services

| Action | Operation | Description |
| --- | --- | --- |
| [Create Agent](actions/create-agent.md) | create | Creates a new chatbot agent in Chatsistant. |
| [Delete Agent](actions/delete-agent.md) | delete | Deletes an existing chatbot agent from Chatsistant. |
| [List Agents](actions/list-agents.md) | read | Retrieves chatbot agent records from Chatsistant. |
| [Update Agent](actions/update-agent.md) | update | Updates an existing chatbot agent in Chatsistant. |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Session](actions/create-session.md) | create | Creates a new chatbot session in Chatsistant. |
| [Delete Session](actions/delete-session.md) | delete | Deletes an existing chatbot session from Chatsistant. |
| [Get Session](actions/get-session.md) | read | Retrieves chatbot session details from Chatsistant. |
| [List Sessions](actions/list-sessions.md) | read | Retrieves chatbot session records from Chatsistant. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Create Source Tag](actions/create-source-tag.md) | create | Creates a new source tag in Chatsistant. |
| [Delete Source Tag](actions/delete-source-tag.md) | delete | Deletes an existing source tag from Chatsistant. |
| [List Source Tags](actions/list-source-tags.md) | read | Retrieves source tag records from Chatsistant. |
| [Update Source Tag](actions/update-source-tag.md) | update | Updates an existing source tag in Chatsistant. |

