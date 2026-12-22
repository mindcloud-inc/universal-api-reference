# ChargeOver: List Transactions

Retrieves billing transaction records from ChargeOver.

```
POST https://connect.mindcloud.co/v2/universal/apps/chargeOver/actions/list-transactions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChargeOver `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chargeOver/actions/list-transactions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chargeOver/actions/list-transactions/run', {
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
      "amount": 1,
      "applied": 1,
      "customer_id": 1,
      "gateway_transid": "string",
      "transaction_date": "string",
      "transaction_id": 1,
      "transaction_method": "string",
      "transaction_status_name": "Ava Chen",
      "transaction_type_name": "Ava Chen",
      "url_self": "https://example.com",
      "void_datetime": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number |  |
| `applied` | number |  |
| `customer_id` | number |  |
| `gateway_transid` | string |  |
| `transaction_date` | string |  |
| `transaction_id` | number |  |
| `transaction_method` | string |  |
| `transaction_status_name` | string |  |
| `transaction_type_name` | string |  |
| `url_self` | string |  |
| `void_datetime` | string |  |

## Native endpoint

Through the native ChargeOver API, this operation is `GET /transaction` (base URL `https://{{credentials.siteName}}.chargeover.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-transactions.md) for the provider-specific parameters and requirements.

