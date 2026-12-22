# <img src="https://images.mindcloud.co/apps/icons/filestack-icon-filled-256_1774648920509.png" alt="Filestack logo" width="28" height="28"> Filestack: Universal API

Filestack File API integration for uploading, retrieving metadata for, overwriting, downloading, and deleting files via Filestack handles.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/filestack/latest
- **Category:** Content & Files / Storage
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.filestack.com
- **Vendor API docs:** https://www.filestack.com/docs/api/file/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get File Metadata](actions/get-file-metadata.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/filestack/actions/get-file-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "handle": "DCL5K46FS3OIxb5iuKby"
  }
}'
```

## Actions (5)

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete File](actions/delete-file.md) | delete | Deletes an existing file from Filestack. |
| [Get File Metadata](actions/get-file-metadata.md) | read | Retrieves file metadata from Filestack. |
| [Store File From URL](actions/store-file-from-url.md) | create | Creates a new file in Filestack from a URL. |

### Workflow Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workflow Status](actions/get-workflow-status.md) | read | Retrieves workflow status from Filestack. |
| [Run Workflow On File](actions/run-workflow-on-file.md) | create | Runs a workflow on a file in Filestack. |

