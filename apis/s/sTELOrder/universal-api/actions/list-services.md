# STEL Order: List Services

Retrieves a list of services from STEL Order.

```
POST https://connect.mindcloud.co/v2/universal/apps/sTELOrder/actions/list-services/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a STEL Order `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sTELOrder/actions/list-services/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sTELOrder/actions/list-services/run', {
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
      "deleted": true,
      "description": {},
      "id": 1,
      "inactive": true,
      "name": "Ava Chen",
      "path": "string",
      "promotional": true,
      "reference": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deleted` | boolean |  |
| `description` | object |  |
| `id` | number |  |
| `inactive` | boolean |  |
| `name` | string |  |
| `path` | string |  |
| `promotional` | boolean |  |
| `reference` | string |  |

## Native endpoint

Through the native STEL Order API, this operation is `GET /services` (base URL `https://app.stelorder.com/app`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-services.md) for the provider-specific parameters and requirements.

