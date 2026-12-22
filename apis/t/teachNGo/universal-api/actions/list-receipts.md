# Teach 'n Go: List Receipts

Retrieves receipts from Teach 'n Go.

```
POST https://connect.mindcloud.co/v2/universal/apps/teachNGo/actions/list-receipts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Teach 'n Go `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teachNGo/actions/list-receipts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/teachNGo/actions/list-receipts/run', {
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
| `fromDate` | date | no | Only return receipts issued on or after this date. |
| `toDate` | date | no | Only return receipts issued on or before this date. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "billingDetails": "string",
      "billingName": "Ava Chen",
      "creditUseAmount": "string",
      "currencyCode": "string",
      "dateIssued": "2026-05-07T12:00:00.000Z",
      "discount": "string",
      "id": 1,
      "notes": "string",
      "paidBy": "string",
      "paymentDetails": [
        {
          "discount": "string",
          "paymentDescription": "string",
          "quantity": 1,
          "studentName": "Ava Chen",
          "subtotal": "string",
          "total": "string"
        }
      ],
      "receiptNo": "string",
      "subtotal": "string",
      "total": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billingDetails` | string |  |
| `billingName` | string |  |
| `creditUseAmount` | string |  |
| `currencyCode` | string |  |
| `dateIssued` | date |  |
| `discount` | string |  |
| `id` | number |  |
| `notes` | string |  |
| `paidBy` | string |  |
| `paymentDetails[].discount` | string |  |
| `paymentDetails[].paymentDescription` | string |  |
| `paymentDetails[].quantity` | number |  |
| `paymentDetails[].studentName` | string |  |
| `paymentDetails[].subtotal` | string |  |
| `paymentDetails[].total` | string |  |
| `receiptNo` | string |  |
| `subtotal` | string |  |
| `total` | string |  |

## Native endpoint

Through the native Teach 'n Go API, this operation is `POST /api/v1/receipts` (base URL `https://app.teachngo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-receipts.md) for the provider-specific parameters and requirements.

