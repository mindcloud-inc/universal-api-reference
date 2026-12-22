# <img src="https://images.mindcloud.co/apps/icons/d-onnajameseasy_1775853054403.png" alt="DONNAJAMES Easy logo" width="28" height="28"> DONNAJAMES Easy: Universal API

AI chatbot, agent, session, message, data-source, and source-tag operations for the GPT-Trainer-backed DONNAJAMES Easy workspace.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dONNAJAMESEasy/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 29
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://app.gpt-trainer.com
- **Vendor API docs:** https://guide.gpt-trainer.com/api-reference/api-key-setup

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Fetch All Chatbots](actions/fetch-all-chatbots.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dONNAJAMESEasy/actions/fetch-all-chatbots/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (29)

### Agent

| Action | Operation | Description |
| --- | --- | --- |
| [Create Agent](actions/create-agent.md) | create | Creates a new agent for a chatbot in DONNAJAMES Easy. |
| [Delete Agent](actions/delete-agent.md) | delete | Deletes an existing agent from DONNAJAMES Easy. |
| [Fetch All Agents](actions/fetch-all-agents.md) | read | Retrieves all agents for a chatbot from DONNAJAMES Easy. |
| [Update Agent](actions/update-agent.md) | update | Updates an existing agent in DONNAJAMES Easy. |

### Chatbot

| Action | Operation | Description |
| --- | --- | --- |
| [Create Chatbot](actions/create-chatbot.md) | create | Creates a new chatbot in DONNAJAMES Easy. |
| [Delete Chatbot](actions/delete-chatbot.md) | delete | Deletes an existing chatbot from DONNAJAMES Easy. |
| [Fetch a Chatbot](actions/fetch-a-chatbot.md) | read | Retrieves a chatbot from DONNAJAMES Easy. |
| [Fetch All Chatbots](actions/fetch-all-chatbots.md) | read | Retrieves all chatbots from DONNAJAMES Easy. |
| [Update Chatbot](actions/update-chatbot.md) | update | Updates an existing chatbot in DONNAJAMES Easy. |

### Data Source

| Action | Operation | Description |
| --- | --- | --- |
| [Create QA Source](actions/create-qa-source.md) | create | Creates a new QA source in DONNAJAMES Easy. |
| [Create URL Source](actions/create-url-source.md) | create | Creates a new URL source in DONNAJAMES Easy. |
| [Delete Multiple Sources](actions/delete-multiple-sources.md) | delete | Deletes multiple sources from DONNAJAMES Easy. |
| [Delete Source](actions/delete-source.md) | delete | Deletes an existing source from DONNAJAMES Easy. |
| [Fetch List of Sources](actions/fetch-list-of-sources.md) | read | Retrieves all sources for a chatbot from DONNAJAMES Easy. |
| [Retrain Sources](actions/retrain-sources.md) | update | Retrains URL sources in DONNAJAMES Easy. |
| [Update Source](actions/update-source.md) | update | Updates an existing source in DONNAJAMES Easy. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Create Message](actions/create-message.md) | create | Creates a new session message in DONNAJAMES Easy. |
| [Delete Message](actions/delete-message.md) | delete | Deletes an existing message from DONNAJAMES Easy. |
| [Delete Multiple Messages](actions/delete-multiple-messages.md) | delete | Deletes multiple messages from DONNAJAMES Easy. |
| [Fetch All Messages](actions/fetch-all-messages.md) | read | Retrieves all messages for a session from DONNAJAMES Easy. |
| [Fetch Session History](actions/fetch-session-history.md) | read | Retrieves a session transcript from DONNAJAMES Easy. |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Session](actions/create-session.md) | create | Creates a new session for a chatbot in DONNAJAMES Easy. |
| [Delete Session](actions/delete-session.md) | delete | Deletes an existing session from DONNAJAMES Easy. |
| [Fetch a Session](actions/fetch-a-session.md) | read | Retrieves a chatbot session from DONNAJAMES Easy. |
| [Fetch All Sessions](actions/fetch-all-sessions.md) | read | Retrieves all sessions for a chatbot from DONNAJAMES Easy. |

### Source Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Source Tag](actions/create-source-tag.md) | create | Creates a new source tag in DONNAJAMES Easy. |
| [Delete Source Tag](actions/delete-source-tag.md) | delete | Deletes an existing source tag from DONNAJAMES Easy. |
| [Fetch All Source Tags](actions/fetch-all-source-tags.md) | read | Retrieves all source tags from DONNAJAMES Easy. |
| [Update Source Tag](actions/update-source-tag.md) | update | Updates an existing source tag in DONNAJAMES Easy. |

