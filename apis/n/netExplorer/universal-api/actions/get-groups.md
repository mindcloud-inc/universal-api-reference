# NetExplorer: List Groups



```
POST https://connect.mindcloud.co/v2/universal/apps/netExplorer/actions/get-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NetExplorer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/netExplorer/actions/get-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/netExplorer/actions/get-groups/run', {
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
      "nbObjets": 1,
      "nbTotalObjects": 1,
      "objects": [
        {
          "id": 1,
          "login": "string"
        }
      ],
      "offsetStart": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `nbObjets` | number |  |
| `nbTotalObjects` | number |  |
| `objects` | array<object> |  |
| `objects[].id` | number |  |
| `objects[].login` | string |  |
| `offsetStart` | number |  |

## Native endpoint

Through the native NetExplorer API, this operation is `GET /groups` (base URL `{{credentials.platformBaseUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-groups.md) for the provider-specific parameters and requirements.

