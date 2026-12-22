# <img src="https://images.mindcloud.co/apps/icons/skyvern_1773833568722.png" alt="Skyvern logo" width="28" height="28"> Skyvern: Universal API

Run browser tasks, workflows, and scripts with Skyvern

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/skyvern/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.skyvern.com
- **Vendor API docs:** https://www.skyvern.com/docs/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Folders](actions/list-folders.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/skyvern/actions/list-folders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (22)

### Artifact

| Action | Operation | Description |
| --- | --- | --- |
| [Get Artifact](actions/get-artifact.md) | read | Retrieves a run artifact from Skyvern. |
| [List Run Artifacts](actions/list-run-artifacts.md) | read | Retrieves artifacts for a run from Skyvern. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a new workflow folder in Skyvern. |
| [List Folders](actions/list-folders.md) | read | Retrieves workflow folders for your organization from Skyvern. |

### Run

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Run](actions/cancel-run.md) | update | Cancels a task or workflow run in Skyvern. |
| [Get Run](actions/get-run.md) | read | Retrieves task or workflow run details from Skyvern. |
| [Retry Run Webhook](actions/retry-run-webhook.md) | update | Retries webhook delivery for a run in Skyvern. |

### Runtimeline

| Action | Operation | Description |
| --- | --- | --- |
| [Get Run Timeline](actions/get-run-timeline.md) | read | Retrieves timeline events for a run from Skyvern. |

### Script

| Action | Operation | Description |
| --- | --- | --- |
| [Create Script](actions/create-script.md) | create | Creates a new script in Skyvern. |
| [Get Script](actions/get-script.md) | read | Retrieves a script by ID from Skyvern. |

### Taskrun

| Action | Operation | Description |
| --- | --- | --- |
| [Run File Download Task](actions/run-file-download-task.md) | create | Runs a file download task in Skyvern. |
| [Run Login Task](actions/run-login-task.md) | create | Runs a login automation task in Skyvern. |
| [Run Task](actions/run-task.md) | create | Runs a browser automation task in Skyvern. |

### Workflow

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workflow](actions/create-workflow.md) | create | Creates a new workflow in Skyvern. |
| [Delete Workflow](actions/delete-workflow.md) | delete | Deletes an existing workflow from Skyvern. |
| [Get Workflow](actions/get-workflow.md) | read | Retrieves a workflow by permanent ID from Skyvern. |
| [List Workflows](actions/list-workflows.md) | read | Retrieves workflows and their latest versions from Skyvern. |
| [Update Workflow](actions/update-workflow.md) | update | Updates an existing workflow in Skyvern. |
| [Update Workflow Folder](actions/update-workflow-folder.md) | update | Updates a workflow's folder assignment in Skyvern. |

### Workflowrun

| Action | Operation | Description |
| --- | --- | --- |
| [List Workflow Runs](actions/list-workflow-runs.md) | read | Retrieves workflow runs for your organization from Skyvern. |
| [Run Workflow](actions/run-workflow.md) | create | Runs a workflow in Skyvern. |

### Workflowversion

| Action | Operation | Description |
| --- | --- | --- |
| [List Workflow Versions](actions/list-workflow-versions.md) | read | Retrieves all versions of a workflow from Skyvern. |

