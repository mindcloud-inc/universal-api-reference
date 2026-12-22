# OPN: Search Transfer Schedules

Finds transfer Schedules in OPN by search criteria.

```
POST https://connect.mindcloud.co/v2/universal/apps/oPN/actions/search-transfer-schedules/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OPN `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oPN/actions/search-transfer-schedules/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oPN/actions/search-transfer-schedules/run', {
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
      "aggregate_level": 1,
      "data": [
        {}
      ],
      "filters": {},
      "location": "string",
      "object": "string",
      "order": "string",
      "page": 1,
      "per_page": 1,
      "query": "string",
      "scope": "string",
      "total": 1,
      "total_pages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `aggregate_level` | number |  |
| `data` | array<object> |  |
| `filters` | object |  |
| `location` | string |  |
| `object` | string |  |
| `order` | string |  |
| `page` | number |  |
| `per_page` | number |  |
| `query` | string |  |
| `scope` | string |  |
| `total` | number |  |
| `total_pages` | number |  |

## Native endpoint

Through the native OPN API, this operation is `GET /transfers/schedules/search` (base URL `https://api.omise.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-transfer-schedules.md) for the provider-specific parameters and requirements.

