# Acumatica: List Purchase Receipts



```
POST https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/list-purchase-receipts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Acumatica `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/list-purchase-receipts/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/list-purchase-receipts/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `select` | string | no | Comma-separated entity fields to return. Example: `ReceiptNbr,Type,Status,VendorID`. |
| `expand` | string | no | Comma-separated detail or linked entities to expand. Example: `Details,OrderDetails`. |
| `filter` | string | no | Acumatica OData filter expression used to qualify returned records. Example: `Status eq 'Open'`. |
| `custom` | string | no | Comma-separated custom fields to return. Example: `ReceiptNbr,Status`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_links": {
        "files:put": "https://example.com",
        "self": "https://example.com"
      },
      "BaseCurrencyID": {
        "value": "string"
      },
      "BillDate": {
        "value": "string"
      },
      "Branch": {
        "value": "string"
      },
      "ControlQty": {
        "value": 1
      },
      "CreateBill": {
        "value": true
      },
      "CurrencyEffectiveDate": {
        "value": "string"
      },
      "CurrencyID": {
        "value": "string"
      },
      "CurrencyRate": {
        "value": 1
      },
      "CurrencyRateTypeID": {
        "value": "string"
      },
      "CurrencyReciprocalRate": {
        "value": 1
      },
      "Date": {
        "value": "string"
      },
      "Hold": {
        "value": true
      },
      "id": "string",
      "Location": {
        "value": "string"
      },
      "note": {
        "value": "string"
      },
      "PostPeriod": {
        "value": "string"
      },
      "ProcessReturnWithOriginalCost": {
        "value": true
      },
      "ReceiptNbr": {
        "value": "string"
      },
      "rowNumber": 1,
      "Status": {
        "value": "string"
      },
      "TotalCost": {
        "value": 1
      },
      "TotalQty": {
        "value": 1
      },
      "Type": {
        "value": "string"
      },
      "UnbilledQuantity": {
        "value": 1
      },
      "VendorID": {
        "value": "string"
      },
      "VendorRef": {
        "value": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_links.files:put` | string |  |
| `_links.self` | string |  |
| `BaseCurrencyID.value` | string |  |
| `BillDate.value` | string |  |
| `Branch.value` | string |  |
| `ControlQty.value` | number |  |
| `CreateBill.value` | boolean |  |
| `CurrencyEffectiveDate.value` | string |  |
| `CurrencyID.value` | string |  |
| `CurrencyRate.value` | number |  |
| `CurrencyRateTypeID.value` | string |  |
| `CurrencyReciprocalRate.value` | number |  |
| `Date.value` | string |  |
| `Hold.value` | boolean |  |
| `id` | string |  |
| `Location.value` | string |  |
| `note.value` | string |  |
| `PostPeriod.value` | string |  |
| `ProcessReturnWithOriginalCost.value` | boolean |  |
| `ReceiptNbr.value` | string |  |
| `rowNumber` | number |  |
| `Status.value` | string |  |
| `TotalCost.value` | number |  |
| `TotalQty.value` | number |  |
| `Type.value` | string |  |
| `UnbilledQuantity.value` | number |  |
| `VendorID.value` | string |  |
| `VendorRef.value` | string |  |

## Native endpoint

Through the native Acumatica API, this operation is `GET /entity/{{credentials.endpointName}}/{{credentials.endpointVersion}}/PurchaseReceipt` (base URL `{{credentials.uRL}}`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-purchase-receipts.md) for the provider-specific parameters and requirements.

