# <img src="https://images.mindcloud.co/apps/icons/manus_1773759431396.png" alt="Manus logo" width="28" height="28"> Manus: Universal API

Create and manage Manus projects, tasks, files, and webhooks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/manus/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://manus.im
- **Vendor API docs:** https://open.manus.ai/docs/v1/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/manus/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Create File](actions/create-file.md) | create | Creates a file in Manus and returns a presigned upload URL. |
| [Delete File](actions/delete-file.md) | delete | Deletes a file from Manus and its stored content. |
| [Get File](actions/get-file.md) | read | Retrieves a file from Manus by ID. |
| [List Files](actions/list-files.md) | read | Retrieves the 10 most recently uploaded files from Manus. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Manus. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Manus. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Manus. |
| [Delete Task](actions/delete-task.md) | delete | Deletes a task from Manus. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Manus by ID. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from Manus with optional filtering and pagination. |
| [Update Task](actions/update-task.md) | update | Updates task metadata in Manus. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Manus. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes a webhook from Manus. |

