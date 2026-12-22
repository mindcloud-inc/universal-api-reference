# AI21 Labs: List Library Files

Retrieves documents from your AI21 Labs library.

```
POST https://connect.mindcloud.co/v2/universal/apps/aI21Labs/actions/list-library-files/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AI21 Labs `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aI21Labs/actions/list-library-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aI21Labs/actions/list-library-files/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "createdBy": "string",
      "creationDate": "2026-05-07T12:00:00.000Z",
      "dataSource": "string",
      "fileId": "string",
      "fileType": "string",
      "labels": [
        "string"
      ],
      "lastUpdated": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "path": "string",
      "publicUrl": "https://example.com",
      "sizeBytes": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdBy` | string | The creator or owner identifier when available. |
| `creationDate` | date | The file creation timestamp. |
| `dataSource` | string | The file data-source classification when available. |
| `fileId` | string | The AI21 file identifier. |
| `fileType` | string | The file type reported by AI21. |
| `labels` | array<string> | Labels attached to the file. |
| `lastUpdated` | date | The last updated timestamp. |
| `name` | string | The file name. |
| `path` | string | The file path in the AI21 library. |
| `publicUrl` | string | A public URL for the file when available. |
| `sizeBytes` | number | The file size in bytes. |
| `status` | string | The current processing or availability status. |

## Native endpoint

Through the native AI21 Labs API, this operation is `GET /library/files` (base URL `https://api.ai21.com/studio/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-library-files.md) for the provider-specific parameters and requirements.

