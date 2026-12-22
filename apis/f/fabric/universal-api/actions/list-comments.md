# Fabric: List Comments

Retrieves comments for a resource from Fabric.

```
POST https://connect.mindcloud.co/v2/universal/apps/fabric/actions/list-comments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fabric `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fabric/actions/list-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "resourceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fabric/actions/list-comments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "resourceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accessToken` | string | no | Access token for published-resource comments when required. |
| `limit` | number | no | Maximum number of comments to return. |
| `offset` | number | no | Number of comments to skip before returning results. |
| `resourceId` | string | yes | The Fabric resource ID for the comments to list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "data": {
        "comments": {
          "createdAt": "string",
          "id": "string",
          "modifiedAt": "string",
          "text": "string"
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
| `data.comments` | array<object> |  |
| `data.comments.createdAt` | string |  |
| `data.comments.id` | string |  |
| `data.comments.modifiedAt` | string |  |
| `data.comments.text` | string |  |

## Native endpoint

Through the native Fabric API, this operation is `GET /v2/resources/{resourceId}/comments` (base URL `https://api.fabric.so`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-comments.md) for the provider-specific parameters and requirements.

