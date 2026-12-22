# ServiceTitan: List Inventory Adjustments

Retrieves inventory adjustments from ServiceTitan.

```
POST https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/list-inventory-adjustments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServiceTitan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/list-inventory-adjustments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/list-inventory-adjustments/run', {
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
| `modifiedOnOrAfter` | string | no | Return items modified on or after certain date/time (in UTC) |
| `sort` | string | no | Applies sorting by the specified field: "?sort=+FieldName" for ascending order, "?sort=-FieldName" for descending order. Available fields are: Id, ModifiedOn, CreatedOn. |
| `syncStatuses` | string | no | Filter by a collection of sync statues |
| `ids` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "batch": {
        "id": 1,
        "name": "Ava Chen",
        "number": "string"
      },
      "batchId": 1,
      "businessUnitId": 1,
      "canceledById": {},
      "canceledReason": {},
      "createdById": 1,
      "createdOn": "string",
      "customFields": {},
      "date": "string",
      "dateCanceled": {},
      "externalData": {},
      "id": 1,
      "inventoryLocationId": 1,
      "items": [
        {
          "active": true,
          "code": "string",
          "createdById": 1,
          "createdOn": "string",
          "description": "string",
          "id": 1,
          "modifiedOn": "string",
          "name": "Ava Chen",
          "quantity": 1,
          "serialNumbers": {},
          "skuId": 1
        }
      ],
      "memo": {},
      "modifiedOn": "string",
      "number": "string",
      "referenceNumber": {},
      "syncStatus": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `batch.id` | number |  |
| `batch.name` | string |  |
| `batch.number` | string |  |
| `batchId` | number |  |
| `businessUnitId` | number |  |
| `canceledById` | object |  |
| `canceledReason` | object |  |
| `createdById` | number |  |
| `createdOn` | string |  |
| `customFields` | object |  |
| `date` | string |  |
| `dateCanceled` | object |  |
| `externalData` | object |  |
| `id` | number |  |
| `inventoryLocationId` | number |  |
| `items[].active` | boolean |  |
| `items[].code` | string |  |
| `items[].createdById` | number |  |
| `items[].createdOn` | string |  |
| `items[].description` | string |  |
| `items[].id` | number |  |
| `items[].modifiedOn` | string |  |
| `items[].name` | string |  |
| `items[].quantity` | number |  |
| `items[].serialNumbers` | object |  |
| `items[].skuId` | number |  |
| `memo` | object |  |
| `modifiedOn` | string |  |
| `number` | string |  |
| `referenceNumber` | object |  |
| `syncStatus` | string |  |
| `type` | string |  |

## Native endpoint

Through the native ServiceTitan API, this operation is `GET inventory/v2/tenant/{{credentials.tenant}}/adjustments` (base URL `https://{{credentials.baseUrl}}/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-inventory-adjustments.md) for the provider-specific parameters and requirements.

