# <img src="https://images.mindcloud.co/apps/icons/custom-gptai_1774557694813.png" alt="CustomGPT.ai logo" width="28" height="28"> CustomGPT.ai: Universal API

Create, manage, and analyze AI agents, sources, and conversations

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/customGPTai/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://customgpt.ai/
- **Vendor API docs:** https://docs.customgpt.ai/reference/customgptai-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User Profile](actions/get-current-user-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/customGPTai/actions/get-current-user-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Pages

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Document](actions/delete-document.md) | delete | Deletes a document from a CustomGPT.ai agent. |
| [Get Document Metadata](actions/get-document-metadata.md) | read | Retrieves document metadata from a CustomGPT.ai agent. |
| [List Documents](actions/list-documents.md) | read | Retrieves documents from a CustomGPT.ai agent. |
| [Reindex Document](actions/reindex-document.md) | update | Reindexes a URL-based document in a CustomGPT.ai agent. |
| [Update Document Metadata](actions/update-document-metadata.md) | update | Updates document metadata in a CustomGPT.ai agent. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Agent](actions/create-agent.md) | create | Creates a new agent in CustomGPT.ai. |
| [Delete Agent](actions/delete-agent.md) | delete | Deletes an existing agent from CustomGPT.ai. |
| [Get Agent Details](actions/get-agent-details.md) | read | Retrieves detailed agent information from CustomGPT.ai. |
| [Get Agent Settings](actions/get-agent-settings.md) | read | Retrieves current agent settings from CustomGPT.ai. |
| [Get Agent Statistics](actions/get-agent-statistics.md) | read | Retrieves detailed agent statistics from CustomGPT.ai. |
| [List Agents](actions/list-agents.md) | read | Retrieves all agents from your CustomGPT.ai account. |
| [Update Agent](actions/update-agent.md) | update | Updates an existing agent in CustomGPT.ai. |
| [Update Agent Settings](actions/update-agent-settings.md) | update | Updates current agent settings in CustomGPT.ai. |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Conversation](actions/create-conversation.md) | create | Creates a new conversation in a CustomGPT.ai agent. |
| [List Conversations](actions/list-conversations.md) | read | Retrieves conversations from a CustomGPT.ai agent. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Add Source](actions/add-source.md) | create | Adds a new source to a CustomGPT.ai agent. |
| [List Sources](actions/list-sources.md) | read | Retrieves sources from a CustomGPT.ai agent. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User Profile](actions/get-current-user-profile.md) | read | Retrieves the current user profile from CustomGPT.ai. |

