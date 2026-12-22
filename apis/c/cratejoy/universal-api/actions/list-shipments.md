# Cratejoy: List Shipments

Retrieves shipments from Cratejoy.

```
POST https://connect.mindcloud.co/v2/universal/apps/cratejoy/actions/list-shipments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cratejoy `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cratejoy/actions/list-shipments/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cratejoy/actions/list-shipments/run', {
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
      "adjusted_ordered_at": "2026-05-07T12:00:00.000Z",
      "customer_id": 1,
      "id": 1,
      "shipped_at": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "target_at": "2026-05-07T12:00:00.000Z",
      "tracking_number": "string",
      "type": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `adjusted_ordered_at` | date |  |
| `customer_id` | number |  |
| `id` | number |  |
| `shipped_at` | date |  |
| `status` | string |  |
| `target_at` | date |  |
| `tracking_number` | string |  |
| `type` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Cratejoy API, this operation is `GET /v1/shipments/` (base URL `https://api.cratejoy.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-shipments.md) for the provider-specific parameters and requirements.

