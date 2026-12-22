# Fabric: List Tags

Retrieves tags from Fabric.

```
POST https://connect.mindcloud.co/v2/universal/apps/fabric/actions/list-tags/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fabric `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fabric/actions/list-tags/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fabric/actions/list-tags/run', {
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
| `limit` | number | no | Maximum number of tags to return. |
| `name` | string | no | Filter tags by name. |
| `offset` | number | no | Number of tags to skip before returning results. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "data": {
        "tags": {
          "createdAt": "string",
          "description": "string",
          "id": "string",
          "modifiedAt": "string",
          "name": "Ava Chen",
          "userId": "string"
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `data` | object |  |
| `data.tags` | array<object> |  |
| `data.tags.createdAt` | string |  |
| `data.tags.description` | string |  |
| `data.tags.id` | string |  |
| `data.tags.modifiedAt` | string |  |
| `data.tags.name` | string |  |
| `data.tags.userId` | string |  |

## Native endpoint

Through the native Fabric API, this operation is `GET /v2/tags` (base URL `https://api.fabric.so`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-tags.md) for the provider-specific parameters and requirements.

