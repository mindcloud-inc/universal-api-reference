# <img src="https://images.mindcloud.co/apps/icons/images-28_1776983920879.png" alt="SectorFlow.AI logo" width="28" height="28"> SectorFlow.AI: Universal API

SectorFlow.AI provides an AI platform for accessing and using large language models, workspaces, chat completions, and expert/document workflows through its hosted platform API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sectorFlowAI/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://sectorflow.ai
- **Vendor API docs:** https://docs.sectorflow.ai/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Models](actions/list-models.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sectorFlowAI/actions/list-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (26)

### Audit Logs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Prompt Logs CSV](actions/get-prompt-logs-csv.md) | read |  |

### Chat Completion

| Action | Operation | Description |
| --- | --- | --- |
| [Create Chat Completion](actions/create-chat-completion.md) | create |  |

### Chat History

| Action | Operation | Description |
| --- | --- | --- |
| [Get Chat History](actions/get-chat-history.md) | read |  |

### Chat Thread

| Action | Operation | Description |
| --- | --- | --- |
| [Get Chat Thread](actions/get-chat-thread.md) | read |  |
| [Update Chat Thread Title](actions/update-chat-thread-title.md) | update |  |

### Expert

| Action | Operation | Description |
| --- | --- | --- |
| [Get Expert](actions/get-expert.md) | read |  |
| [List Experts](actions/list-experts.md) | read |  |

### Expert File Content

| Action | Operation | Description |
| --- | --- | --- |
| [Get Expert File Content](actions/get-expert-file-content.md) | read |  |

### Expert Prompt Context

| Action | Operation | Description |
| --- | --- | --- |
| [Get Expert Context For Prompt](actions/get-expert-context-for-prompt.md) | read |  |

### Greeting

| Action | Operation | Description |
| --- | --- | --- |
| [Get Greeting](actions/get-greeting.md) | read |  |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Create Chat Completion Stream](actions/create-chat-completion-stream.md) | create |  |

### Model

| Action | Operation | Description |
| --- | --- | --- |
| [Get Active Models From List](actions/get-active-models-from-list.md) | read |  |
| [Get All Active Models From List](actions/get-all-active-models-from-list.md) | read |  |
| [Get Model](actions/get-model.md) | read |  |
| [List All Models](actions/list-all-models.md) | read |  |
| [List Models](actions/list-models.md) | read |  |

### Models

| Action | Operation | Description |
| --- | --- | --- |
| [Add Model To Team](actions/add-model-to-team.md) | update |  |
| [Create Model](actions/create-model.md) | create |  |
| [Remove Model From Team](actions/remove-model-from-team.md) | update |  |
| [Update Model](actions/update-model.md) | update |  |

### Prompt Log

| Action | Operation | Description |
| --- | --- | --- |
| [Get Paged Prompt Logs](actions/get-paged-prompt-logs.md) | read |  |
| [Search Prompt Logs](actions/search-prompt-logs.md) | read |  |

### Sample Prompt

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sample Prompts](actions/get-sample-prompts.md) | read |  |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workspace](actions/create-workspace.md) | create |  |
| [List Workspaces](actions/list-workspaces.md) | read |  |
| [Update Workspace](actions/update-workspace.md) | update |  |

