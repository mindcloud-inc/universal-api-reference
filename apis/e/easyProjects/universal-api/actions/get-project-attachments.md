# Easy Projects: Get Project Attachments

Retrieves attachments from a specific Easy Projects project.

```
POST https://connect.mindcloud.co/v2/universal/apps/easyProjects/actions/get-project-attachments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Easy Projects `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyProjects/actions/get-project-attachments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/easyProjects/actions/get-project-attachments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Birdview project ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "canDelete": true,
      "downloadUrl": "https://example.com",
      "externalLink": "https://example.com",
      "fileLength": 1,
      "fileName": "Ava Chen",
      "fileType": "string",
      "hasThumbnail": true,
      "id": 1,
      "messageId": 1,
      "thumbnailUrl": "https://example.com",
      "version": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `canDelete` | boolean |  |
| `downloadUrl` | string |  |
| `externalLink` | string |  |
| `fileLength` | number |  |
| `fileName` | string |  |
| `fileType` | string |  |
| `hasThumbnail` | boolean |  |
| `id` | number |  |
| `messageId` | number |  |
| `thumbnailUrl` | string |  |
| `version` | number |  |

## Native endpoint

Through the native Easy Projects API, this operation is `GET /api/v1/projects/:id/attachments` (base URL `https://api.go.easyprojects.net/api/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-project-attachments.md) for the provider-specific parameters and requirements.

