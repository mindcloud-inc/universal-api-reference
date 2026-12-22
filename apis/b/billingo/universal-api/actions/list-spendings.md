# Billingo: List Spendings

Retrieves spending items from Billingo by due date.

```
POST https://connect.mindcloud.co/v2/universal/apps/billingo/actions/list-spendings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Billingo `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/billingo/actions/list-spendings/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/billingo/actions/list-spendings/run', {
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
      "category": "string",
      "currency": "string",
      "due_date": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "invoice_date": "2026-05-07T12:00:00.000Z",
      "invoice_number": "string",
      "organization_id": 1,
      "partner": {},
      "payment_method": "string",
      "total_gross": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string |  |
| `currency` | string |  |
| `due_date` | date |  |
| `id` | number |  |
| `invoice_date` | date |  |
| `invoice_number` | string |  |
| `organization_id` | number |  |
| `partner` | object |  |
| `payment_method` | string |  |
| `total_gross` | number |  |

## Native endpoint

Through the native Billingo API, this operation is `GET /spendings` (base URL `https://api.billingo.hu/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-spendings.md) for the provider-specific parameters and requirements.

