# Fabric: List Resource Roots

Retrieves resource roots from Fabric.

```
POST https://connect.mindcloud.co/v2/universal/apps/fabric/actions/list-resource-roots/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fabric `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fabric/actions/list-resource-roots/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fabric/actions/list-resource-roots/run', {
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
      "count": 1,
      "data": {
        "integrations": [
          {}
        ],
        "resources": {},
        "roots": [
          {}
        ]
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
| `data.integrations` | array<object> |  |
| `data.resources` | object |  |
| `data.roots` | array<object> |  |

## Native endpoint

Through the native Fabric API, this operation is `GET /v2/resource-roots` (base URL `https://api.fabric.so`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-resource-roots.md) for the provider-specific parameters and requirements.

