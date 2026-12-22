# <img src="https://images.mindcloud.co/apps/icons/airiam-ai_1775853694832.png" alt="Airiam AI logo" width="28" height="28"> Airiam AI: Universal API

Use Airiam AI to manage workspaces, models, AI experts, and chat workflows from the Airiam REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/airiamAI/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ai.airiam.com
- **Vendor API docs:** https://docs.ai.airiam.com/reference/getting-started-with-the-airiam-ai-restapi

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Workspaces](actions/list-workspaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/airiamAI/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Chat Thread

| Action | Operation | Description |
| --- | --- | --- |
| [Get Chat History](actions/get-chat-history.md) | read | Retrieves chat history for a workspace in Airiam AI. |

### Expert

| Action | Operation | Description |
| --- | --- | --- |
| [Create Expert](actions/create-expert.md) | create | Creates or updates an expert in Airiam AI. |
| [Delete Expert](actions/delete-expert.md) | delete | Deletes an existing expert from Airiam AI. |
| [Get Expert](actions/get-expert.md) | read | Retrieves an expert from Airiam AI. |
| [List Experts](actions/list-experts.md) | read | Retrieves a list of experts from Airiam AI. |

### Expert File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Expert File](actions/delete-expert-file.md) | delete | Deletes an existing expert file from Airiam AI. |
| [Get Expert File Content](actions/get-expert-file-content.md) | read | Retrieves expert file content from Airiam AI. |

### Greeting

| Action | Operation | Description |
| --- | --- | --- |
| [Get Greeting](actions/get-greeting.md) | read | Retrieves the greeting for a workspace in Airiam AI. |

### Model

| Action | Operation | Description |
| --- | --- | --- |
| [Add Model To Team](actions/add-model-to-team.md) | update | Adds a model to the team in Airiam AI. |
| [Create Model](actions/create-model.md) | create | Creates a new model in Airiam AI. |
| [Get All Models](actions/get-all-models.md) | read | Retrieves all models from Airiam AI. |
| [Get Model](actions/get-model.md) | read | Retrieves a model from Airiam AI by model ID. |
| [List All Models With Body](actions/list-all-models-post.md) | read | Retrieves all active models from Airiam AI by model IDs. |
| [List Models](actions/list-models.md) | read | Retrieves a list of models from Airiam AI. |
| [List Models With Body](actions/list-models-post.md) | read | Retrieves active models from Airiam AI by model IDs. |
| [Remove Model From Team](actions/remove-model-from-team.md) | update | Removes a model from the team in Airiam AI. |
| [Update Model](actions/update-model.md) | update | Updates an existing model in Airiam AI. |

### Sample Prompt

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sample Prompts](actions/get-sample-prompts.md) | read | Retrieves sample prompts for a workspace in Airiam AI. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workspace](actions/create-workspace.md) | create | Creates a new workspace in Airiam AI. |
| [Delete Workspace](actions/delete-workspace.md) | delete | Deletes an existing workspace from Airiam AI. |
| [Get Workspace](actions/get-workspace.md) | read | Retrieves a workspace from Airiam AI. |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves a list of workspaces from Airiam AI. |
| [Update Workspace](actions/update-workspace.md) | update | Updates an existing workspace in Airiam AI. |
| [Update Workspace Model](actions/update-workspace-model.md) | update | Updates a workspace model in Airiam AI. |

