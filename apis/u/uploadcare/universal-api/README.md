# <img src="https://images.mindcloud.co/apps/icons/uploadcare-logo_1773930365397.png" alt="Uploadcare logo" width="28" height="28"> Uploadcare: Universal API

Upload, manage, convert, and deliver files

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/uploadcare/latest
- **Category:** Content & Files / Storage
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://uploadcare.com/
- **Vendor API docs:** https://uploadcare.com/api-refs/rest-api/v0.7.0/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Files](actions/list-files.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uploadcare/actions/list-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Delete Files](actions/batch-delete-files.md) | delete | Deletes multiple files from Uploadcare storage. |
| [Batch Store Files](actions/batch-store-files.md) | update | Stores multiple files in Uploadcare storage. |
| [Convert Document](actions/convert-document.md) | create | Creates a document conversion in Uploadcare. |
| [Convert Video](actions/convert-video.md) | create | Creates a video conversion in Uploadcare. |
| [Copy File To Local Storage](actions/copy-file-to-local-storage.md) | create | Creates a local storage copy in Uploadcare. |
| [Delete File](actions/delete-file.md) | delete | Deletes an existing file from Uploadcare storage. |
| [Delete File Metadata Key](actions/delete-file-metadata-key.md) | delete | Deletes a file metadata key from Uploadcare. |
| [Get Document Conversion Info](actions/get-document-conversion-info.md) | read | Retrieves document conversion info from Uploadcare. |
| [Get Document Conversion Status](actions/get-document-conversion-status.md) | read | Retrieves document conversion status from Uploadcare by token. |
| [Get File](actions/get-file.md) | read | Retrieves a file record from Uploadcare. |
| [Get File Metadata](actions/get-file-metadata.md) | read | Retrieves all file metadata from Uploadcare. |
| [Get File Metadata Value](actions/get-file-metadata-value.md) | read | Retrieves a file metadata value from Uploadcare by key. |
| [List Files](actions/list-files.md) | read | Retrieves all files from your Uploadcare project. |
| [Store File](actions/store-file.md) | update | Stores an existing file in Uploadcare. |
| [Update File Metadata Value](actions/update-file-metadata-value.md) | update | Updates a file metadata value in Uploadcare. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Group](actions/delete-group.md) | delete | Deletes an existing group from Uploadcare. |
| [Get Group](actions/get-group.md) | read | Retrieves a group record from Uploadcare. |
| [List Groups](actions/list-groups.md) | read | Retrieves all groups from your Uploadcare project. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves current project details from Uploadcare. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Uploadcare. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes a webhook from Uploadcare by target URL. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves all webhooks from your Uploadcare project. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Uploadcare. |

