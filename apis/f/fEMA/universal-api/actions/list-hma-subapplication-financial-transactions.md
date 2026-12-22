# FEMA: List HMA Subapplication Financial Transactions

Retrieves HMA subapplication financial transactions from FEMA.

```
POST https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-hma-subapplication-financial-transactions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FEMA `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-hma-subapplication-financial-transactions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-hma-subapplication-financial-transactions/run', {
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
      "accsLine": "string",
      "amount": 1,
      "commitmentIdentifier": "string",
      "fundCode": "string",
      "id": "string",
      "paymentNumber": "string",
      "subapplicationIdentifier": "string",
      "transactionDate": "2026-05-07T12:00:00.000Z",
      "transactionType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accsLine` | string |  |
| `amount` | number |  |
| `commitmentIdentifier` | string |  |
| `fundCode` | string |  |
| `id` | string |  |
| `paymentNumber` | string |  |
| `subapplicationIdentifier` | string |  |
| `transactionDate` | date |  |
| `transactionType` | string |  |

## Native endpoint

Through the native FEMA API, this operation is `GET /v1/HmaSubapplicationsFinancialTransactions` (base URL `https://www.fema.gov/api/open`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-hma-subapplication-financial-transactions.md) for the provider-specific parameters and requirements.

