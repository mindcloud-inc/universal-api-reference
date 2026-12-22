# Google Drive: Search Files and Folders

Search Files & Folders in Google Drive.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleDrive/actions/search-files-and-folders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Drive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleDrive/actions/search-files-and-folders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleDrive/actions/search-files-and-folders/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `parents` | list<string> | no | Optionally, select a specific folder to search for files in. |
| `mimeType` | list<string> | no | Restrict the search to specific file types. If you want all file types, leave this field blank. One of: `document`, `file`, `folder`, `spreadsheet`. Default: `application/vnd.google-apps.file`. |
| `searchType` | list<string> | no | Searching with 'Name' requires a Search Type. File Name Contains or File Name is Exactly. Use contains when looking for more than 1 file. Example, File Name Contains: 'PO# ' One of: `CONTAINS`, `EQUALS`. Default: `CONTAINS`. |
| `q` | string | no | Enter a File/Folder Name or type a phrase to search in file content. Example, "TEMPLATES". Then enter a "Search Type". |
| `fields` | string | no | Default: `*`. |
| `orderBy` | string | no | name,recency,etc. Default: `recency`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "kind": "string",
      "mimeType": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `kind` | string |  |
| `mimeType` | string |  |
| `name` | string |  |

## Native endpoint

Through the native Google Drive API, this operation is `GET /drive/v3/files` (base URL `https://www.googleapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-files-and-folders.md) for the provider-specific parameters and requirements.

