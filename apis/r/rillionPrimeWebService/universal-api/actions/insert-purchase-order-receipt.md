# Rillion Prime Web Service: Insert Purchase Order Receipt

Insert a purchase order receipt in Prime.

```
POST https://connect.mindcloud.co/v2/universal/apps/rillionPrimeWebService/actions/insert-purchase-order-receipt/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rillion Prime Web Service `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rillionPrimeWebService/actions/insert-purchase-order-receipt/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "purchaseOrderReceipt": {},
    "purchaseOrderReceipt.ean": "string",
    "purchaseOrderReceipt.purchaseOrderNo": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rillionPrimeWebService/actions/insert-purchase-order-receipt/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "purchaseOrderReceipt": {},
      "purchaseOrderReceipt.ean": "string",
      "purchaseOrderReceipt.purchaseOrderNo": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `purchaseOrderReceipt` | object | yes | Fill in the fields below, or use Use Variables ({}) on this object to map the whole payload from a previous step. Field semantics: Prime Integration Tables, PurchaseOrderReceipt section. |
| `purchaseOrderReceipt.ean` | string | yes | EAN/GLN of the company to which the order belongs |
| `purchaseOrderReceipt.purchaseOrderNo` | string | yes | Order number |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `purchaseOrderReceipt.supplierPurchaseOrderNo` | string | no | The supplier’s order number |
| `purchaseOrderReceipt.plannedDeliveryDate` | date | no | Planned delivery date |
| `purchaseOrderReceipt.confirmedDeliveryDate` | date | no | Planned delivery date |
| `purchaseOrderReceipt.status` | string | no | Purchase order status: 2=Order confirmed (default); 3=Delivery notified |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Rillion Prime Web Service API returns.

## Native endpoint

Through the native Rillion Prime Web Service API, this operation is `POST` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/insert-purchase-order-receipt.md) for the provider-specific parameters and requirements.

