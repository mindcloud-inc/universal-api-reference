# <img src="https://images.mindcloud.co/apps/icons/dust_1773771323984.png" alt="Dust logo" width="28" height="28"> Dust: Universal API

Ask Dust agents and manage workspace knowledge

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dust/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://dust.tt
- **Vendor API docs:** https://docs.dust.tt/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Agents](actions/list-agents.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dust/actions/list-agents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Agent

| Action | Operation | Description |
| --- | --- | --- |
| [List Agents](actions/list-agents.md) | read | Retrieves agent configurations from the Dust workspace. |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Conversation](actions/create-conversation.md) | create | Creates a new conversation in Dust. |
| [Get Conversation](actions/get-conversation.md) | read | Retrieves a conversation from Dust by ID. |

### Data Source

| Action | Operation | Description |
| --- | --- | --- |
| [Get Data Sources](actions/get-data-sources.md) | read | Retrieves data sources from a Dust space. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Search Data Source](actions/search-data-source.md) | read |  |
| [Upsert Document](actions/upsert-document.md) | create |  |

### Space

| Action | Operation | Description |
| --- | --- | --- |
| [List Spaces](actions/list-spaces.md) | read | Retrieves available spaces from the Dust workspace. |

