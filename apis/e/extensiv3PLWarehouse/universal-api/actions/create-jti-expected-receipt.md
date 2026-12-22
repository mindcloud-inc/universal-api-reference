# Extensiv 3PL Warehouse: Create JTI Expected Receipt



```
POST https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/create-jti-expected-receipt/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Extensiv 3PL Warehouse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/create-jti-expected-receipt/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerIdentifier": {},
    "facilityIdentifier": {},
    "referenceNum": "string",
    "expectedDate": "string",
    "carrier": "string",
    "scacCode": "string",
    "warehouseTransactionSourceEnum": 1,
    "transactionEntryType": 1,
    "isReturn": true,
    "receiveItems[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/create-jti-expected-receipt/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerIdentifier": {},
      "facilityIdentifier": {},
      "referenceNum": "string",
      "expectedDate": "string",
      "carrier": "string",
      "scacCode": "string",
      "warehouseTransactionSourceEnum": 1,
      "transactionEntryType": 1,
      "isReturn": true,
      "receiveItems[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerIdentifier` | object | yes |  |
| `facilityIdentifier` | object | yes |  |
| `referenceNum` | string | yes |  |
| `poNum` | string | no |  |
| `expectedDate` | string | yes |  |
| `receiptAdviceNumber` | string | no |  |
| `billOfLading` | string | no |  |
| `carrier` | string | yes |  |
| `scacCode` | string | yes |  |
| `trailerNumber` | string | no |  |
| `warehouseTransactionSourceEnum` | number | yes |  |
| `transactionEntryType` | number | yes |  |
| `isReturn` | boolean | yes |  |
| `receiveItems[]` | array<object> | yes |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Extensiv 3PL Warehouse API returns.

## Native endpoint

Through the native Extensiv 3PL Warehouse API, this operation is `POST /inventory/receivers` (base URL `{{credentials.connection}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-jti-expected-receipt.md) for the provider-specific parameters and requirements.

