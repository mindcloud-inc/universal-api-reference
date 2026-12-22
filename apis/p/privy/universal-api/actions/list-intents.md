# Privy: List Intents

Retrieves a list of intents from Privy.

```
POST https://connect.mindcloud.co/v2/universal/apps/privy/actions/list-intents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Privy `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/privy/actions/list-intents/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/privy/actions/list-intents/run', {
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
      "data": [
        {
          "created_at": 1,
          "created_by_id": "string",
          "expires_at": 1,
          "intent_type": "string",
          "resource_id": "string",
          "status": "string"
        }
      ],
      "next_cursor": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].created_at` | number |  |
| `data[].created_by_id` | string |  |
| `data[].expires_at` | number |  |
| `data[].intent_type` | string |  |
| `data[].resource_id` | string |  |
| `data[].status` | string |  |
| `next_cursor` | string |  |

## Native endpoint

Through the native Privy API, this operation is `GET /v1/intents` (base URL `https://api.privy.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-intents.md) for the provider-specific parameters and requirements.

