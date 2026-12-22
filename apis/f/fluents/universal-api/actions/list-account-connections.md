# Fluents: List Account Connections

Retrieves account connections from your Fluents account.

```
POST https://connect.mindcloud.co/v2/universal/apps/fluents/actions/list-account-connections/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fluents `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fluents/actions/list-account-connections/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fluents/actions/list-account-connections/run', {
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
      "has_more": true,
      "items": [
        {}
      ],
      "page": 1,
      "size": 1,
      "total": 1,
      "total_is_estimated": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `has_more` | boolean |  |
| `items` | array<object> |  |
| `page` | number |  |
| `size` | number |  |
| `total` | number |  |
| `total_is_estimated` | boolean |  |

## Native endpoint

Through the native Fluents API, this operation is `GET /account_connections/list` (base URL `https://api.fluents.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-account-connections.md) for the provider-specific parameters and requirements.

