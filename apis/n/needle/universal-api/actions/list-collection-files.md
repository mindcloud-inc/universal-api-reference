# Needle: List Collection Files

Retrieves files from a Needle collection.

```
POST https://connect.mindcloud.co/v2/universal/apps/needle/actions/list-collection-files/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Needle `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/needle/actions/list-collection-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "collectionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/needle/actions/list-collection-files/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "collectionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `collectionId` | string | yes | ID of the collection whose files will be listed |

## Response

```json
{
  "success": true,
  "data": [
    {
      "connectorId": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "md5Hash": "string",
      "name": "Ava Chen",
      "size": 1,
      "status": "string",
      "type": "string",
      "url": "https://example.com",
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `connectorId` | string |  |
| `createdAt` | date |  |
| `id` | string |  |
| `md5Hash` | string |  |
| `name` | string |  |
| `size` | number |  |
| `status` | string |  |
| `type` | string |  |
| `url` | string |  |
| `userId` | string |  |

## Native endpoint

Through the native Needle API, this operation is `GET /api/v1/collections/:collectionId/files` (base URL `https://needle.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-collection-files.md) for the provider-specific parameters and requirements.

