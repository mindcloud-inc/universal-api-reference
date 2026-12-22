# Postmark: List Servers

Retrieves servers from Postmark.

```
POST https://connect.mindcloud.co/v2/universal/apps/postmark/actions/list-servers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Postmark `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postmark/actions/list-servers/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postmark/actions/list-servers/run', {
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
      "Servers": [
        [
          {}
        ]
      ],
      "TotalCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Servers[]` | array<object> |  |
| `Servers[].Color` | string |  |
| `Servers[].DeliveryType` | string |  |
| `Servers[].ID` | number |  |
| `Servers[].InboundAddress` | string |  |
| `Servers[].Name` | string |  |
| `Servers[].ServerLink` | string |  |
| `TotalCount` | number |  |

## Native endpoint

Through the native Postmark API, this operation is `GET /servers` (base URL `https://api.postmarkapp.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-servers.md) for the provider-specific parameters and requirements.

