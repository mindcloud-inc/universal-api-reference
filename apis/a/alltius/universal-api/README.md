# <img src="https://images.mindcloud.co/apps/icons/alltius_1775826974569.png" alt="Alltius logo" width="28" height="28"> Alltius: Universal API

Query assistants and review Alltius chat sessions and reports

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/alltius/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.alltius.ai
- **Vendor API docs:** https://app.alltius.ai/api/platform/documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Verify Connection](actions/verify-connection.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/alltius/actions/verify-connection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [Ask Assistant](actions/ask-assistant.md) | read | Submits a user query to an Alltius assistant. |
| [Delete User Chat Sessions](actions/delete-user-chat-sessions.md) | delete | Deletes chat sessions for an Alltius user. |
| [Get Chat History](actions/get-chat-history.md) | read | Retrieves chat history for an Alltius session. |
| [Get Chat Sessions By User](actions/get-chat-sessions-by-user.md) | read | Retrieves chat sessions for an Alltius user. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Rate Response](actions/rate-response.md) | update | Updates feedback for an Alltius assistant response. |
| [Verify Connection](actions/verify-connection.md) | read | Submits a test prompt to verify an Alltius connection. |

