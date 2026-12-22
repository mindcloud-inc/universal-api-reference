# inFlow Inventory: List Vendors

Retrieves vendor records from inFlow Inventory.

```
POST https://connect.mindcloud.co/v2/universal/apps/inFlowInventory/actions/list-vendors/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a inFlow Inventory `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/inFlowInventory/actions/list-vendors/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/inFlowInventory/actions/list-vendors/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "contactName": "Ava Chen",
      "currencyId": "string",
      "defaultAddressId": "string",
      "defaultCarrier": "string",
      "defaultPaymentMethod": "string",
      "defaultPaymentTermsId": "string",
      "discount": "string",
      "email": "ava@example.com",
      "fax": "string",
      "isActive": true,
      "isTaxInclusivePricing": true,
      "lastModifiedById": "string",
      "lastModifiedDttm": "2026-05-07T12:00:00.000Z",
      "leadTimeDays": 1,
      "name": "Ava Chen",
      "phone": "string",
      "remarks": "string",
      "taxingSchemeId": "string",
      "timestamp": "string",
      "vendorId": "string",
      "website": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contactName` | string |  |
| `currencyId` | string |  |
| `defaultAddressId` | string |  |
| `defaultCarrier` | string |  |
| `defaultPaymentMethod` | string |  |
| `defaultPaymentTermsId` | string |  |
| `discount` | string |  |
| `email` | string |  |
| `fax` | string |  |
| `isActive` | boolean |  |
| `isTaxInclusivePricing` | boolean |  |
| `lastModifiedById` | string |  |
| `lastModifiedDttm` | date |  |
| `leadTimeDays` | number |  |
| `name` | string |  |
| `phone` | string |  |
| `remarks` | string |  |
| `taxingSchemeId` | string |  |
| `timestamp` | string |  |
| `vendorId` | string |  |
| `website` | string |  |

## Native endpoint

Through the native inFlow Inventory API, this operation is `GET /vendors` (base URL `https://cloudapi.inflowinventory.com/{{credentials.companyId}}`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-vendors.md) for the provider-specific parameters and requirements.

