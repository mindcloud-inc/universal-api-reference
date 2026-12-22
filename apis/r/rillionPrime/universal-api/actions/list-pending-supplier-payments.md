# Rillion Prime Pay: List Pending Supplier Payments



```
POST https://connect.mindcloud.co/v2/universal/apps/rillionPrime/actions/list-pending-supplier-payments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rillion Prime Pay `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rillionPrime/actions/list-pending-supplier-payments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "supplierId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rillionPrime/actions/list-pending-supplier-payments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "supplierId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `supplierId` | string | yes | Supplier ID to list pending payments for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "paymentApprovedCount": 1,
      "paymentAwaitingApprovalCount": 1,
      "paymentCreatedCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `paymentApprovedCount` | number |  |
| `paymentAwaitingApprovalCount` | number |  |
| `paymentCreatedCount` | number |  |

## Native endpoint

Through the native Rillion Prime Pay API, this operation is `GET /payment/supplier/payments/pending` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-pending-supplier-payments.md) for the provider-specific parameters and requirements.

