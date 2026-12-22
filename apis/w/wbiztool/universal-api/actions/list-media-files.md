# Wbiztool: List Media Files

Retrieves media files from Wbiztool.

```
POST https://connect.mindcloud.co/v2/universal/apps/wbiztool/actions/list-media-files/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wbiztool `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wbiztool/actions/list-media-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wbiztool/actions/list-media-files/run', {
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
| `page` | number | no | Results page number. |
| `limit` | number | no | Maximum number of files to return. |
| `fileType` | string | no | Filter files by type, such as image or document. |
| `search` | string | no | Search text applied to media file names. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "fileExtension": "string",
      "fileName": "Ava Chen",
      "fileSize": 1,
      "fileSizeDisplay": "string",
      "fileType": "string",
      "fileUrl": "https://example.com",
      "id": 1,
      "isImage": true,
      "mimeType": "string",
      "originalFileName": "Ava Chen",
      "uploadedBy": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `fileExtension` | string |  |
| `fileName` | string |  |
| `fileSize` | number |  |
| `fileSizeDisplay` | string |  |
| `fileType` | string |  |
| `fileUrl` | string |  |
| `id` | number |  |
| `isImage` | boolean |  |
| `mimeType` | string |  |
| `originalFileName` | string |  |
| `uploadedBy` | string |  |

## Native endpoint

Through the native Wbiztool API, this operation is `POST /media/list/` (base URL `https://wbiztool.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-media-files.md) for the provider-specific parameters and requirements.

