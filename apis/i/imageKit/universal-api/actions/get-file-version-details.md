# ImageKit.io: Get File Version Details

Retrieves file version details from ImageKit.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/imageKit/actions/get-file-version-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ImageKit.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/imageKit/actions/get-file-version-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/imageKit/actions/get-file-version-details/run', {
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
| `fileId` | string | no |  |
| `versionId` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "embeddedMetadata": {
        "dateCreated": "2026-05-07T12:00:00.000Z",
        "dateTimeCreated": "2026-05-07T12:00:00.000Z"
      },
      "fileId": "string",
      "filePath": "string",
      "fileType": "string",
      "hasAlpha": true,
      "height": 1,
      "isPrivateFile": true,
      "isPublished": true,
      "mime": "string",
      "name": "Ava Chen",
      "size": 1,
      "thumbnail": "string",
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com",
      "versionInfo": {
        "id": "string",
        "name": "Ava Chen"
      },
      "width": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `embeddedMetadata.dateCreated` | date |  |
| `embeddedMetadata.dateTimeCreated` | date |  |
| `fileId` | string |  |
| `filePath` | string |  |
| `fileType` | string |  |
| `hasAlpha` | boolean |  |
| `height` | number |  |
| `isPrivateFile` | boolean |  |
| `isPublished` | boolean |  |
| `mime` | string |  |
| `name` | string |  |
| `size` | number |  |
| `thumbnail` | string |  |
| `type` | string |  |
| `updatedAt` | date |  |
| `url` | string |  |
| `versionInfo.id` | string |  |
| `versionInfo.name` | string |  |
| `width` | number |  |

## Native endpoint

Through the native ImageKit.io API, this operation is `GET /files/:fileId/versions/:versionId` (base URL `https://api.imagekit.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-file-version-details.md) for the provider-specific parameters and requirements.

