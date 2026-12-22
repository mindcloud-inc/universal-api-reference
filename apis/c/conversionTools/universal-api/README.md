# <img src="https://images.mindcloud.co/apps/icons/conversion-tools_1773956200361.png" alt="Conversion Tools logo" width="28" height="28"> Conversion Tools: Universal API

Convert files, documents, media, and structured data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/conversionTools/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://conversiontools.io
- **Vendor API docs:** https://conversiontools.io/api-documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Authenticated User Info](actions/get-authenticated-user-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/conversionTools/actions/get-authenticated-user-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Download File](actions/download-file.md) | read | Downloads a file from Conversion Tools. |
| [Get File Metadata](actions/get-file-metadata.md) | read | Retrieves file metadata from Conversion Tools. |
| [Upload File](actions/upload-file.md) | create | Uploads a new file to Conversion Tools. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Conversion Task](actions/create-conversion-task.md) | create | Creates a new conversion task in Conversion Tools. |
| [Delete Task Files Immediately](actions/delete-task-files-immediately.md) | delete | Permanently deletes a task's files from Conversion Tools. |
| [Get Task Status](actions/get-task-status.md) | read | Retrieves the current status of a conversion task from Conversion Tools. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves up to 50 recent conversion tasks from Conversion Tools. |
| [Update Task Retention](actions/update-task-retention.md) | update | Updates an existing task retention mode in Conversion Tools. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Configuration](actions/get-api-configuration.md) | read | Retrieves available conversion types and options from Conversion Tools. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Authenticated User Info](actions/get-authenticated-user-info.md) | read | Retrieves authenticated user info from Conversion Tools. |

