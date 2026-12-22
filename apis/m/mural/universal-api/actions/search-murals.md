# Mural: Search Murals

Finds murals in Mural by search query.

```
POST https://connect.mindcloud.co/v2/universal/apps/mural/actions/search-murals/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mural `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mural/actions/search-murals/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string",
    "workspaceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mural/actions/search-murals/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string",
      "workspaceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | The text this search query is for. |
| `workspaceId` | string | yes | Unique identifier of a workspace. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdBy": "string",
      "createdOn": 1,
      "id": "string",
      "roomId": 1,
      "status": "string",
      "thumbnailUrl": "https://example.com",
      "title": "string",
      "updatedBy": "string",
      "workspaceId": "string",
      "workspaceName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdBy` | string |  |
| `createdOn` | number |  |
| `id` | string |  |
| `roomId` | number |  |
| `status` | string |  |
| `thumbnailUrl` | string |  |
| `title` | string |  |
| `updatedBy` | string |  |
| `workspaceId` | string |  |
| `workspaceName` | string |  |

## Native endpoint

Through the native Mural API, this operation is `GET /search/:workspaceId/murals` (base URL `https://app.mural.co/api/public/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-murals.md) for the provider-specific parameters and requirements.

