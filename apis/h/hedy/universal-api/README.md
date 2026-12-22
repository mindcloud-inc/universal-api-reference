# <img src="https://images.mindcloud.co/apps/icons/hedy_1774032367171.png" alt="Hedy logo" width="28" height="28"> Hedy: Universal API

Access sessions, highlights, todos, topics, and webhooks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hedy/latest
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.hedy.ai
- **Vendor API docs:** https://app.swaggerhub.com/apis-docs/HedyAI/hedy-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Sessions](actions/list-sessions.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hedy/actions/list-sessions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (22)

### Highlight

| Action | Operation | Description |
| --- | --- | --- |
| [Get Highlight Details](actions/get-highlight-details.md) | read | Retrieves a highlight from Hedy. |
| [List Highlights](actions/list-highlights.md) | read | Retrieves highlight records from Hedy. |
| [List Session Highlights](actions/list-session-highlights.md) | read | Retrieves highlights for a Hedy session. |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Get Session Details](actions/get-session-details.md) | read | Retrieves a session from Hedy. |
| [List Sessions](actions/list-sessions.md) | read | Retrieves session records from Hedy. |
| [List Topic Sessions](actions/list-topic-sessions.md) | read | Retrieves sessions for a Hedy topic. |

### Session Context

| Action | Operation | Description |
| --- | --- | --- |
| [Create Session Context](actions/create-session-context.md) | create | Creates a new session context in Hedy. |
| [Delete Session Context](actions/delete-session-context.md) | delete | Deletes a session context from Hedy. |
| [Get Session Context](actions/get-session-context.md) | read | Retrieves a session context from Hedy. |
| [List Session Contexts](actions/list-session-contexts.md) | read | Retrieves session context records from Hedy. |
| [Update Session Context](actions/update-session-context.md) | update | Updates an existing session context in Hedy. |

### To-do Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Session To-Do Item](actions/get-session-to-do-item.md) | read | Retrieves a to-do item from a Hedy session. |
| [List Session To-Do Items](actions/list-session-to-do-items.md) | read | Retrieves to-do items for a Hedy session. |
| [List To-Do Items](actions/list-to-do-items.md) | read | Retrieves to-do items from Hedy. |

### Topic

| Action | Operation | Description |
| --- | --- | --- |
| [Create Topic](actions/create-topic.md) | create | Creates a new topic in Hedy. |
| [Delete Topic](actions/delete-topic.md) | delete | Deletes a topic from Hedy. |
| [Get Topic Details](actions/get-topic-details.md) | read | Retrieves a topic from Hedy. |
| [List Topics](actions/list-topics.md) | read | Retrieves topics from Hedy. |
| [Update Topic](actions/update-topic.md) | update | Updates an existing topic in Hedy. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Hedy. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes a webhook from Hedy. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Hedy. |

