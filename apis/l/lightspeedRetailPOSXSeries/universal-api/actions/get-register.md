# Lightspeed Retail POS (X-Series): Get Register

Retrieves a register from Lightspeed Retail POS (X-Series).

```
POST https://connect.mindcloud.co/v2/universal/apps/lightspeedRetailPOSXSeries/actions/get-register/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lightspeed Retail POS (X-Series) `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lightspeedRetailPOSXSeries/actions/get-register/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "registerId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lightspeedRetailPOSXSeries/actions/get-register/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "registerId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `registerId` | string | yes | The register ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "askForNoteOnSave": "string",
      "askForUserOnSale": "string",
      "attributes": "string",
      "buttonLayoutId": "string",
      "cashManagedPaymentTypeId": "string",
      "deletedAt": "string",
      "emailReceipt": "ava@example.com",
      "id": "string",
      "invoicePrefix": "string",
      "invoiceSequence": "string",
      "invoiceSuffix": "string",
      "isOpen": "string",
      "isQuickKeysEnabled": "string",
      "name": "Ava Chen",
      "outletId": "string",
      "printNoteOnReceipt": "string",
      "printReceipt": "string",
      "receiptTemplateId": "string",
      "registerCloseTime": "string",
      "registerOpenSequenceId": "string",
      "registerOpenTime": "string",
      "showDiscountsOnReceipts": "string",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `askForNoteOnSave` | string |  |
| `askForUserOnSale` | string |  |
| `attributes` | string |  |
| `buttonLayoutId` | string |  |
| `cashManagedPaymentTypeId` | string |  |
| `deletedAt` | string |  |
| `emailReceipt` | string |  |
| `id` | string |  |
| `invoicePrefix` | string |  |
| `invoiceSequence` | string |  |
| `invoiceSuffix` | string |  |
| `isOpen` | string |  |
| `isQuickKeysEnabled` | string |  |
| `name` | string |  |
| `outletId` | string |  |
| `printNoteOnReceipt` | string |  |
| `printReceipt` | string |  |
| `receiptTemplateId` | string |  |
| `registerCloseTime` | string |  |
| `registerOpenSequenceId` | string |  |
| `registerOpenTime` | string |  |
| `showDiscountsOnReceipts` | string |  |
| `version` | string |  |

## Native endpoint

Through the native Lightspeed Retail POS (X-Series) API, this operation is `GET /api/2.0/registers/:register_id` (base URL `https://{{credentials.authorizeRequest.domain_prefix}}.retail.lightspeed.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-register.md) for the provider-specific parameters and requirements.

