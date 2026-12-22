# JVZoo: Get Transaction Summary

Retrieves a transaction summary from JVZoo.

```
POST https://connect.mindcloud.co/v2/universal/apps/jVZoo/actions/get-transaction-summary/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a JVZoo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jVZoo/actions/get-transaction-summary/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "payKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jVZoo/actions/get-transaction-summary/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "payKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `payKey` | string | yes | The payKey for the transaction you want JVZoo to summarize. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "date": "2026-05-07T12:00:00.000Z",
      "firstName": "Ava",
      "lastName": "Chen",
      "paypalEmail": "ava@example.com",
      "price": "string",
      "productId": 1,
      "productName": "Ava Chen",
      "status": "string",
      "transactionId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `date` | date | Transaction timestamp. |
| `firstName` | string | Customer first name. |
| `lastName` | string | Customer last name. |
| `paypalEmail` | string | PayPal email address. |
| `price` | string | Transaction price. |
| `productId` | number | Product ID. |
| `productName` | string | Product name. |
| `status` | string | Transaction status. |
| `transactionId` | string | JVZoo transaction identifier. |

## Native endpoint

Through the native JVZoo API, this operation is `GET /transactions/summaries/:paykey` (base URL `https://api.jvzoo.com/v2.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-transaction-summary.md) for the provider-specific parameters and requirements.

