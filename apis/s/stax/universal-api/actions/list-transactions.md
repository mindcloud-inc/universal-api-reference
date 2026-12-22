# Stax: List Transactions

Retrieves transactions from Stax.

```
POST https://connect.mindcloud.co/v2/universal/apps/stax/actions/list-transactions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stax `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stax/actions/list-transactions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stax/actions/list-transactions/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `direction` | string | no | Sort direction. |
| `page` | string | no | Page number for paginated transaction results. |
| `sort` | string | no | Transaction sort field. |
| `status` | string | no | Transaction status selector. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "customerId": "string",
      "id": "string",
      "status": "string",
      "total": 1,
      "transactionType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string | Creation timestamp. |
| `customerId` | string | Associated customer identifier. |
| `id` | string | Stax transaction identifier. |
| `status` | string | Transaction status. |
| `total` | number | Transaction total amount. |
| `transactionType` | string | Transaction type. |

## Native endpoint

Through the native Stax API, this operation is `GET /transaction` (base URL `https://apiprod.fattlabs.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-transactions.md) for the provider-specific parameters and requirements.

