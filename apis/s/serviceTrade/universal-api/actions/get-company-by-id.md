# ServiceTrade: Get Company by ID

Retrieves a company from ServiceTrade by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/serviceTrade/actions/get-company-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServiceTrade `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/serviceTrade/actions/get-company-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/serviceTrade/actions/get-company-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyId` | number | yes | ID of the company to retrieve |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": {
        "city": "string",
        "postalCode": "string",
        "state": "string",
        "street": "string"
      },
      "created": 1,
      "customer": true,
      "externalIds": {
        "quickbooks": "string"
      },
      "id": 1,
      "name": "Ava Chen",
      "partsVendor": true,
      "phoneNumber": "string",
      "primeContractor": true,
      "refNumber": "string",
      "serviceLinesProvided": [
        {
          "abbr": "string",
          "id": 1,
          "name": "Ava Chen",
          "trade": "string"
        }
      ],
      "status": "string",
      "updated": 1,
      "uri": "string",
      "vendor": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address.city` | string |  |
| `address.postalCode` | string |  |
| `address.state` | string |  |
| `address.street` | string |  |
| `created` | number |  |
| `customer` | boolean |  |
| `externalIds.quickbooks` | string |  |
| `id` | number |  |
| `name` | string |  |
| `partsVendor` | boolean |  |
| `phoneNumber` | string |  |
| `primeContractor` | boolean |  |
| `refNumber` | string |  |
| `serviceLinesProvided[].abbr` | string |  |
| `serviceLinesProvided[].id` | number |  |
| `serviceLinesProvided[].name` | string |  |
| `serviceLinesProvided[].trade` | string |  |
| `status` | string |  |
| `updated` | number |  |
| `uri` | string |  |
| `vendor` | boolean |  |

## Native endpoint

Through the native ServiceTrade API, this operation is `GET company/:companyId` (base URL `https://api.servicetrade.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-company-by-id.md) for the provider-specific parameters and requirements.

