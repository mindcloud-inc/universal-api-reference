# inFlow Inventory: Get Customer

Retrieves an existing customer from inFlow Inventory.

```
POST https://connect.mindcloud.co/v2/universal/apps/inFlowInventory/actions/get-customer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a inFlow Inventory `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/inFlowInventory/actions/get-customer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/inFlowInventory/actions/get-customer/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | string | yes | The inFlow customer ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contactName": "Ava Chen",
      "customerId": "string",
      "defaultBillingAddressId": "string",
      "defaultLocationId": "string",
      "defaultPaymentMethod": "string",
      "defaultPaymentTermsId": "string",
      "defaultSalesRep": "string",
      "defaultSalesRepTeamMemberId": "string",
      "defaultShippingAddressId": "string",
      "discount": "string",
      "email": "ava@example.com",
      "fax": "string",
      "isActive": true,
      "lastModifiedById": "string",
      "lastModifiedDttm": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "phone": "string",
      "pricingSchemeId": "string",
      "remarks": "string",
      "taxExemptNumber": "string",
      "taxingSchemeId": "string",
      "timestamp": "string",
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
| `customerId` | string |  |
| `defaultBillingAddressId` | string |  |
| `defaultLocationId` | string |  |
| `defaultPaymentMethod` | string |  |
| `defaultPaymentTermsId` | string |  |
| `defaultSalesRep` | string |  |
| `defaultSalesRepTeamMemberId` | string |  |
| `defaultShippingAddressId` | string |  |
| `discount` | string |  |
| `email` | string |  |
| `fax` | string |  |
| `isActive` | boolean |  |
| `lastModifiedById` | string |  |
| `lastModifiedDttm` | date |  |
| `name` | string |  |
| `phone` | string |  |
| `pricingSchemeId` | string |  |
| `remarks` | string |  |
| `taxExemptNumber` | string |  |
| `taxingSchemeId` | string |  |
| `timestamp` | string |  |
| `website` | string |  |

## Native endpoint

Through the native inFlow Inventory API, this operation is `GET /customers/:customerId` (base URL `https://cloudapi.inflowinventory.com/{{credentials.companyId}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-customer.md) for the provider-specific parameters and requirements.

