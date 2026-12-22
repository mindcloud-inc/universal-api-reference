# <img src="https://images.mindcloud.co/apps/icons/stack-ai_1775223348232.png" alt="Stack AI logo" width="28" height="28"> Stack AI: Universal API

Build, manage, and inspect Stack AI folders, connections, tools, and related runtime resources.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/stackAI/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.stackai.com
- **Vendor API docs:** https://docs.stackai.com/api-reference/manager

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Personal Folder](actions/get-user-personal-folder.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stackAI/actions/get-user-personal-folder/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Custom Tool

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Tool](actions/create-custom-tool.md) | create |  |
| [Delete Custom Tool](actions/delete-custom-tool.md) | delete |  |
| [List Custom Tools](actions/list-custom-tools.md) | read |  |
| [Update Custom Tool](actions/update-custom-tool.md) | update |  |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create |  |
| [Delete Folder](actions/delete-folder.md) | delete |  |
| [Get Folder](actions/get-folder.md) | read |  |
| [Get User Personal Folder](actions/get-user-personal-folder.md) | read |  |
| [Query Folders](actions/query-folders.md) | read |  |
| [Update Folder](actions/update-folder.md) | update |  |

### Knowledge Base

| Action | Operation | Description |
| --- | --- | --- |
| [Create Knowledge Base](actions/create-knowledge-base.md) | create |  |
| [Get Knowledge Base by ID](actions/get-knowledge-base-by-id.md) | read |  |
| [List Knowledge Bases](actions/list-knowledge-bases.md) | read |  |
| [Synchronize Knowledge Base](actions/synchronize-knowledge-base.md) | update |  |
| [Update Knowledge Base](actions/update-knowledge-base.md) | update |  |

### Knowledge Base Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Create Resource](actions/create-resource.md) | create |  |
| [Get Resource by ID](actions/get-resource-by-id.md) | read |  |
| [List Resources](actions/list-resources.md) | read |  |

### Provider

| Action | Operation | Description |
| --- | --- | --- |
| [Get StackAI Provider](actions/get-stackai-provider.md) | read |  |
| [List StackAI Providers](actions/list-stackai-providers.md) | read |  |

### Provider Action

| Action | Operation | Description |
| --- | --- | --- |
| [Get Action by Provider and ID](actions/get-action-by-provider-and-id.md) | read |  |

### Provider Action Input

| Action | Operation | Description |
| --- | --- | --- |
| [Get Action Inputs](actions/get-action-inputs.md) | read |  |

### Provider Action Option

| Action | Operation | Description |
| --- | --- | --- |
| [Get Action Options](actions/get-action-options.md) | read |  |

### Provider Action Output

| Action | Operation | Description |
| --- | --- | --- |
| [Get Action Outputs](actions/get-action-outputs.md) | read |  |

### Provider Action Run

| Action | Operation | Description |
| --- | --- | --- |
| [Run Action](actions/run-action.md) | create |  |

### Provider Trigger

| Action | Operation | Description |
| --- | --- | --- |
| [Get Trigger by Provider and ID](actions/get-trigger-by-provider-and-id.md) | read |  |

### Stackai Action

| Action | Operation | Description |
| --- | --- | --- |
| [List StackAI Actions](actions/list-stackai-actions.md) | read |  |

### Stackai Tool

| Action | Operation | Description |
| --- | --- | --- |
| [List StackAI Tools](actions/list-stackai-tools.md) | read |  |

### Stackai Trigger

| Action | Operation | Description |
| --- | --- | --- |
| [List StackAI Triggers](actions/list-stackai-triggers.md) | read |  |

### Storage Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Storage Usage](actions/get-storage-usage.md) | read |  |

