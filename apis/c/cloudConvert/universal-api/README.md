# <img src="https://images.mindcloud.co/apps/icons/logo_1775242370858.png" alt="CloudConvert logo" width="28" height="28"> CloudConvert: Universal API

Convert files, documents, images, video, audio, and PDFs through CloudConvert jobs and tasks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cloudConvert/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://cloudconvert.com
- **Vendor API docs:** https://cloudconvert.com/docs/getting-started/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudConvert/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Format

| Action | Operation | Description |
| --- | --- | --- |
| [List Supported Formats](actions/list-supported-formats.md) | read | Retrieves supported conversion formats from CloudConvert. |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job](actions/create-job.md) | create | Creates a job in your CloudConvert account. |
| [Delete Job](actions/delete-job.md) | delete | Deletes a job from your CloudConvert account. |
| [Get Job](actions/get-job.md) | read | Retrieves a job from your CloudConvert account. |
| [List Jobs](actions/list-jobs.md) | read | Retrieves jobs from your CloudConvert account. |
| [Wait for Job](actions/wait-for-job.md) | read | Waits for a CloudConvert job to finish. |

### Operation

| Action | Operation | Description |
| --- | --- | --- |
| [List Possible Operations](actions/list-possible-operations.md) | read | Retrieves available file operations from CloudConvert. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Task](actions/cancel-task.md) | update | Cancels a task in your CloudConvert account. |
| [Create Archive Task](actions/create-archive-task.md) | create | Creates an archive task in CloudConvert. |
| [Create Convert Task](actions/create-convert-task.md) | create | Creates a convert task in CloudConvert. |
| [Create Export URL Task](actions/create-export-url-task.md) | create | Creates an export-by-URL task in CloudConvert. |
| [Create Import URL Task](actions/create-import-url-task.md) | create | Creates an import-by-URL task in CloudConvert. |
| [Create Merge Task](actions/create-merge-task.md) | create | Creates a merge task in CloudConvert. |
| [Create Metadata Task](actions/create-metadata-task.md) | create | Creates a metadata task in CloudConvert. |
| [Create Upload Task](actions/create-upload-task.md) | create | Creates an upload task in CloudConvert. |
| [Delete Task](actions/delete-task.md) | delete | Deletes a task from your CloudConvert account. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from your CloudConvert account. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from your CloudConvert account. |
| [Retry Task](actions/retry-task.md) | create | Retries a task in your CloudConvert account. |
| [Wait for Task](actions/wait-for-task.md) | read | Waits for a CloudConvert task to finish. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from CloudConvert. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a webhook in your CloudConvert account. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes a webhook from your CloudConvert account. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from your CloudConvert account. |

