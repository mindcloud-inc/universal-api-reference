# iPaymu: Check Transaction

Get realtime details and status for an iPaymu transaction.

```
POST https://connect.mindcloud.co/v2/universal/apps/iPaymu/actions/check-transaction/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a iPaymu `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iPaymu/actions/check-transaction/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "transactionId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iPaymu/actions/check-transaction/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "transactionId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `transactionId` | number | yes | iPaymu transaction identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "buyerEmail": "ava@example.com",
      "buyerName": "Ava Chen",
      "buyerPhone": "string",
      "createdDate": "string",
      "expiredDate": "string",
      "fee": 1,
      "isLocked": true,
      "notes": "string",
      "paidStatus": "string",
      "paymentChannel": "string",
      "paymentCode": "string",
      "paymentMethod": "string",
      "paymentName": "Ava Chen",
      "receiver": "string",
      "referenceId": "string",
      "relatedId": 1,
      "sender": "string",
      "sessionId": "string",
      "settlementDate": {},
      "status": 1,
      "statusDesc": "string",
      "subTotal": 1,
      "successDate": {},
      "transactionId": 1,
      "type": 1,
      "typeDesc": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number |  |
| `buyerEmail` | string |  |
| `buyerName` | string |  |
| `buyerPhone` | string |  |
| `createdDate` | string |  |
| `expiredDate` | string |  |
| `fee` | number |  |
| `isLocked` | boolean |  |
| `notes` | string |  |
| `paidStatus` | string |  |
| `paymentChannel` | string |  |
| `paymentCode` | string |  |
| `paymentMethod` | string |  |
| `paymentName` | string |  |
| `receiver` | string |  |
| `referenceId` | string |  |
| `relatedId` | number |  |
| `sender` | string |  |
| `sessionId` | string |  |
| `settlementDate` | object |  |
| `status` | number |  |
| `statusDesc` | string |  |
| `subTotal` | number |  |
| `successDate` | object |  |
| `transactionId` | number |  |
| `type` | number |  |
| `typeDesc` | string |  |

## Native endpoint

Through the native iPaymu API, this operation is `POST /transaction` (base URL `https://my.ipaymu.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-transaction.md) for the provider-specific parameters and requirements.

