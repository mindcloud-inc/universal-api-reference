# ChargeOver: List Usage Records

Retrieves metered usage records from ChargeOver.

```
POST https://connect.mindcloud.co/v2/universal/apps/chargeOver/actions/list-usage-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChargeOver `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chargeOver/actions/list-usage-records/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chargeOver/actions/list-usage-records/run', {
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
      "external_key": "string",
      "from": "string",
      "line_item_id": 1,
      "to": "string",
      "usage_history_id": 1,
      "usage_value": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `external_key` | string |  |
| `from` | string |  |
| `line_item_id` | number |  |
| `to` | string |  |
| `usage_history_id` | number |  |
| `usage_value` | number |  |

## Native endpoint

Through the native ChargeOver API, this operation is `GET /usage` (base URL `https://{{credentials.siteName}}.chargeover.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-usage-records.md) for the provider-specific parameters and requirements.

