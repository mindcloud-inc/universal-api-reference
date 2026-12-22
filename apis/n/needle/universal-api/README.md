# <img src="https://images.mindcloud.co/apps/icons/needle_1775752353473.png" alt="Needle logo" width="28" height="28"> Needle: Universal API

Create, search, and manage Needle collections and files

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/needle/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://needle.app
- **Vendor API docs:** https://docs.needle.app/docs/api-reference/needle-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get File Upload URL](actions/get-file-upload-url.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/needle/actions/get-file-upload-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contentType": "application/pdf"
  }
}'
```

## Actions (10)

### Collections

| Action | Operation | Description |
| --- | --- | --- |
| [Create Collection](actions/create-collection.md) | create | Creates a new collection in Needle. |
| [Get Collection Details](actions/get-collection-details.md) | read | Retrieves details for a collection from Needle. |
| [Get Collection Stats](actions/get-collection-stats.md) | read | Retrieves statistics for a collection from Needle. |
| [List Collections](actions/list-collections.md) | read | Retrieves all collections from Needle. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Add Files To Collection](actions/add-files-to-collection.md) | create | Adds files to a collection in Needle. |
| [Delete Files From Collection](actions/delete-files-from-collection.md) | delete | Deletes files from a collection in Needle. |
| [Get File Download URL](actions/get-file-download-url.md) | read | Retrieves a signed file download URL from Needle. |
| [Get File Upload URL](actions/get-file-upload-url.md) | read | Retrieves a signed file upload URL from Needle. |
| [List Collection Files](actions/list-collection-files.md) | read | Retrieves files from a Needle collection. |
| [Search Collection](actions/search-collection.md) | read | Searches a collection in Needle by query. |

