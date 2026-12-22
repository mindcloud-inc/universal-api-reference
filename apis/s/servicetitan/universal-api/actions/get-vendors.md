# ServiceTitan: List Vendors

Retrieves vendors from ServiceTitan.

```
POST https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/get-vendors/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServiceTitan `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/get-vendors/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/get-vendors/run', {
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
| `ids` | string | no |  |
| `name` | string | no | Returns vendors whose name contains the supplied value (partial, case-insensitive match). |
| `customFieldName` | string | no | Name of a vendor custom field to filter by (e.g. Foundation ID). Use together with Custom Field Value. |
| `customFieldValue` | string | no | Value the custom field must have (e.g. 10565). Use together with Custom Field Name. |
| `active` | string | no | Default: `any`. |
| `createdBefore` | string | no |  |
| `createdOnOrAfter` | string | no |  |
| `externalDataApplicationGuid` | string | no |  |
| `externalDataKey` | string | no |  |
| `externalDataValues` | string | no |  |
| `includeTotal` | boolean | no |  |
| `modifiedBefore` | string | no |  |
| `modifiedOnOrAfter` | string | no |  |
| `sort` | string | no |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customFieldOperator` | string | no | How to combine more than one custom field filter: And or Or. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "address": {
        "city": {},
        "country": {},
        "state": {},
        "street": "string",
        "unit": "string",
        "zip": {}
      },
      "contactInfo": {
        "email": {},
        "fax": {},
        "firstName": {},
        "lastName": {},
        "phone": "string"
      },
      "createdOn": "string",
      "defaultTaxRate": 1,
      "deliveryOption": "string",
      "externalData": {},
      "id": 1,
      "isMobileCreationRestricted": true,
      "isTruckReplenishment": true,
      "memo": "string",
      "modifiedOn": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `address.city` | object |  |
| `address.country` | object |  |
| `address.state` | object |  |
| `address.street` | string |  |
| `address.unit` | string |  |
| `address.zip` | object |  |
| `contactInfo.email` | object |  |
| `contactInfo.fax` | object |  |
| `contactInfo.firstName` | object |  |
| `contactInfo.lastName` | object |  |
| `contactInfo.phone` | string |  |
| `createdOn` | string |  |
| `defaultTaxRate` | number |  |
| `deliveryOption` | string |  |
| `externalData` | object |  |
| `id` | number |  |
| `isMobileCreationRestricted` | boolean |  |
| `isTruckReplenishment` | boolean |  |
| `memo` | string |  |
| `modifiedOn` | string |  |
| `name` | string |  |

## Native endpoint

Through the native ServiceTitan API, this operation is `GET inventory/v2/tenant/{{credentials.tenant}}/vendors` (base URL `https://{{credentials.baseUrl}}/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-vendors.md) for the provider-specific parameters and requirements.

