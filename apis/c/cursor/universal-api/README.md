# <img src="https://images.mindcloud.co/apps/icons/cursor_1776800593308.png" alt="Cursor logo" width="28" height="28"> Cursor: Universal API

Create and manage Cursor Cloud Agents that work asynchronously on GitHub repositories, including agent launch, status, conversation, artifacts, models, repositories, and API key metadata.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cursor/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://cursor.com
- **Vendor API docs:** https://cursor.com/docs/cloud-agent/api/endpoints

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [API Key Info](actions/api-key-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cursor/actions/api-key-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (12)

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [API Key Info](actions/api-key-info.md) | read |  |

### Artifact

| Action | Operation | Description |
| --- | --- | --- |
| [List Agent Artifacts](actions/list-agent-artifacts.md) | read |  |

### Artifact Download Url

| Action | Operation | Description |
| --- | --- | --- |
| [Get Agent Artifact Download URL](actions/get-agent-artifact-download-url.md) | read |  |

### Cloud Agent

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Agent](actions/delete-agent.md) | delete |  |
| [Get Agent Status](actions/get-agent-status.md) | read |  |
| [Launch Agent](actions/launch-agent.md) | create |  |
| [List Agents](actions/list-agents.md) | read |  |
| [Stop Agent](actions/stop-agent.md) | update |  |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Agent Conversation](actions/get-agent-conversation.md) | read |  |

### Follow-up

| Action | Operation | Description |
| --- | --- | --- |
| [Add Followup](actions/add-followup.md) | create |  |

### Model

| Action | Operation | Description |
| --- | --- | --- |
| [List Models](actions/list-models.md) | read |  |

### Repository

| Action | Operation | Description |
| --- | --- | --- |
| [List GitHub Repositories](actions/list-github-repositories.md) | read |  |

