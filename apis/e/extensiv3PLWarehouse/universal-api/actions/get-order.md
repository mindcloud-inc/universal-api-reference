# Extensiv 3PL Warehouse: Get Order

Retrieves an order from Extensiv 3PL Warehouse.

```
POST https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/get-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Extensiv 3PL Warehouse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/get-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orderId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/get-order/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orderId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orderId` | number | yes | Extensiv order identifier. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `detail` | string | no | Optional order detail level. |
| `itemDetail` | string | no | Optional order item detail level. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addFreightToCod": true,
      "billingCode": "string",
      "etag": "string",
      "externalId": "string",
      "invoiceNumber": "string",
      "Links": {
        "edit": {
          "href": "https://example.com",
          "templated": true
        },
        "http://api": {
          "3plcentral": {
            "com/rels/customers/customer": {
              "href": "https://example.com"
            },
            "com/rels/customers/itemsummaries": {
              "href": "https://example.com"
            },
            "com/rels/orders/fulfillinv": {
              "href": "https://example.com"
            },
            "com/rels/orders/items": {
              "href": "https://example.com",
              "templated": true
            },
            "com/rels/orders/orderasnmark": {
              "href": "https://example.com"
            },
            "com/rels/orders/orderasnsent": {
              "href": "https://example.com"
            },
            "com/rels/orders/orderfilesummaries": {
              "href": "https://example.com"
            },
            "com/rels/orders/orderrouting": {
              "href": "https://example.com"
            },
            "com/rels/orders/packages": {
              "href": "https://example.com",
              "templated": true
            },
            "com/rels/orders/savedelements": {
              "href": "https://example.com"
            },
            "com/rels/properties/facility": {
              "href": "https://example.com"
            }
          }
        },
        "self": {
          "href": "https://example.com"
        }
      },
      "notes": "string",
      "numUnits1": 1,
      "poNum": "string",
      "readOnly": {
        "asnCandidate": 1,
        "asnSent": true,
        "chargesPending": true,
        "createdByIdentifier": {
          "id": 1,
          "name": "Ava Chen"
        },
        "creationDate": "string",
        "customerIdentifier": {
          "id": 1,
          "name": "Ava Chen"
        },
        "deferNotification": true,
        "exportModuleIds": "string",
        "facilityIdentifier": {
          "id": 1,
          "name": "Ava Chen"
        },
        "fullyAllocated": true,
        "importModuleId": 1,
        "isClosed": true,
        "lastModifiedByIdentifier": {
          "id": 1,
          "name": "Ava Chen"
        },
        "lastModifiedDate": "string",
        "loadedState": 1,
        "orderId": 1,
        "packStarted": true,
        "parcelLabelType": 1,
        "pickStarted": true,
        "processDate": "string",
        "routeCandidate": 1,
        "routeSent": true,
        "status": 1,
        "transactionEntryType": 1,
        "warehouseTransactionSourceType": 1
      },
      "referenceNum": "string",
      "routingInfo": {
        "account": "string",
        "billOfLading": "string",
        "carrier": "string",
        "doorNumber": "string",
        "isCod": true,
        "isInsurance": true,
        "loadNumber": "string",
        "mode": "string",
        "requiresDeliveryConf": true,
        "requiresReturnReceipt": true,
        "scacCode": "string",
        "sealNumber": "string",
        "shipPointZip": "string",
        "trackingNumber": "string",
        "trailerNumber": "string"
      },
      "totalVolume": 1,
      "totalWeight": 1,
      "upsIsResidential": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addFreightToCod` | boolean |  |
| `billingCode` | string |  |
| `etag` | string | Current response ETag for optimistic concurrency updates. |
| `externalId` | string |  |
| `invoiceNumber` | string |  |
| `Links.edit.href` | string |  |
| `Links.edit.templated` | boolean |  |
| `Links.http://api.3plcentral.com/rels/customers/customer.href` | string |  |
| `Links.http://api.3plcentral.com/rels/customers/itemsummaries.href` | string |  |
| `Links.http://api.3plcentral.com/rels/orders/fulfillinv.href` | string |  |
| `Links.http://api.3plcentral.com/rels/orders/items.href` | string |  |
| `Links.http://api.3plcentral.com/rels/orders/items.templated` | boolean |  |
| `Links.http://api.3plcentral.com/rels/orders/orderasnmark.href` | string |  |
| `Links.http://api.3plcentral.com/rels/orders/orderasnsent.href` | string |  |
| `Links.http://api.3plcentral.com/rels/orders/orderfilesummaries.href` | string |  |
| `Links.http://api.3plcentral.com/rels/orders/orderrouting.href` | string |  |
| `Links.http://api.3plcentral.com/rels/orders/packages.href` | string |  |
| `Links.http://api.3plcentral.com/rels/orders/packages.templated` | boolean |  |
| `Links.http://api.3plcentral.com/rels/orders/savedelements.href` | string |  |
| `Links.http://api.3plcentral.com/rels/properties/facility.href` | string |  |
| `Links.self.href` | string |  |
| `notes` | string |  |
| `numUnits1` | number |  |
| `poNum` | string |  |
| `readOnly.asnCandidate` | number |  |
| `readOnly.asnSent` | boolean |  |
| `readOnly.chargesPending` | boolean |  |
| `readOnly.createdByIdentifier.id` | number |  |
| `readOnly.createdByIdentifier.name` | string |  |
| `readOnly.creationDate` | string |  |
| `readOnly.customerIdentifier.id` | number |  |
| `readOnly.customerIdentifier.name` | string |  |
| `readOnly.deferNotification` | boolean |  |
| `readOnly.exportModuleIds` | string |  |
| `readOnly.facilityIdentifier.id` | number |  |
| `readOnly.facilityIdentifier.name` | string |  |
| `readOnly.fullyAllocated` | boolean |  |
| `readOnly.importModuleId` | number |  |
| `readOnly.isClosed` | boolean |  |
| `readOnly.lastModifiedByIdentifier.id` | number |  |
| `readOnly.lastModifiedByIdentifier.name` | string |  |
| `readOnly.lastModifiedDate` | string |  |
| `readOnly.loadedState` | number |  |
| `readOnly.orderId` | number |  |
| `readOnly.packStarted` | boolean |  |
| `readOnly.parcelLabelType` | number |  |
| `readOnly.pickStarted` | boolean |  |
| `readOnly.processDate` | string |  |
| `readOnly.routeCandidate` | number |  |
| `readOnly.routeSent` | boolean |  |
| `readOnly.status` | number |  |
| `readOnly.transactionEntryType` | number |  |
| `readOnly.warehouseTransactionSourceType` | number |  |
| `referenceNum` | string |  |
| `routingInfo.account` | string |  |
| `routingInfo.billOfLading` | string |  |
| `routingInfo.carrier` | string |  |
| `routingInfo.doorNumber` | string |  |
| `routingInfo.isCod` | boolean |  |
| `routingInfo.isInsurance` | boolean |  |
| `routingInfo.loadNumber` | string |  |
| `routingInfo.mode` | string |  |
| `routingInfo.requiresDeliveryConf` | boolean |  |
| `routingInfo.requiresReturnReceipt` | boolean |  |
| `routingInfo.scacCode` | string |  |
| `routingInfo.sealNumber` | string |  |
| `routingInfo.shipPointZip` | string |  |
| `routingInfo.trackingNumber` | string |  |
| `routingInfo.trailerNumber` | string |  |
| `totalVolume` | number |  |
| `totalWeight` | number |  |
| `upsIsResidential` | boolean |  |

## Native endpoint

Through the native Extensiv 3PL Warehouse API, this operation is `GET /orders/:order_id` (base URL `{{credentials.connection}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-order.md) for the provider-specific parameters and requirements.

