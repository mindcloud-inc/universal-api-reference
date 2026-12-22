# xMatters: Get conference bridges

Retrieves conference bridges from your xMatters instance.

```
POST https://connect.mindcloud.co/v2/universal/apps/xMatters/actions/get-conference-bridges/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a xMatters `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xMatters/actions/get-conference-bridges/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xMatters/actions/get-conference-bridges/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "data": [
        {
          "description": "string",
          "id": "string",
          "links": {
            "self": "https://example.com"
          },
          "meetingLink": "https://example.com",
          "name": "Ava Chen",
          "pauseBeforeBridgePrompt": 1,
          "preferredConnectionType": "string",
          "staticBridgeNumber": true,
          "tollFreeNumber": "string",
          "tollNumber": "string"
        }
      ],
      "links": {
        "self": "https://example.com"
      },
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `data[].description` | string |  |
| `data[].id` | string |  |
| `data[].links.self` | string |  |
| `data[].meetingLink` | string |  |
| `data[].name` | string |  |
| `data[].pauseBeforeBridgePrompt` | number |  |
| `data[].preferredConnectionType` | string |  |
| `data[].staticBridgeNumber` | boolean |  |
| `data[].tollFreeNumber` | string |  |
| `data[].tollNumber` | string |  |
| `links.self` | string |  |
| `total` | number |  |

## Native endpoint

Through the native xMatters API, this operation is `GET conference-bridges` (base URL `https://mindcloud.xmatters.com/api/xm/1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-conference-bridges.md) for the provider-specific parameters and requirements.

