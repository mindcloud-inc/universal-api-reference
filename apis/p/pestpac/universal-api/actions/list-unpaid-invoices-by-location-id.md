# PestPac: List Unpaid Invoices by Location Id



```
POST https://connect.mindcloud.co/v2/universal/apps/pestpac/actions/list-unpaid-invoices-by-location-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PestPac `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pestpac/actions/list-unpaid-invoices-by-location-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "locationId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pestpac/actions/list-unpaid-invoices-by-location-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "locationId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `locationId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountType": "string",
      "active": true,
      "address": "string",
      "address2": "string",
      "alternatePhone": "string",
      "billToID": 1,
      "branch": "string",
      "branchID": 1,
      "city": "Ava Chen",
      "company": "string",
      "doNotGeocode": true,
      "email": "ava@example.com",
      "firstName": "Ava",
      "internalIdentifier": "string",
      "lastName": "Chen",
      "latitude": 1,
      "locationCode": "string",
      "locationID": 1,
      "longitude": 1,
      "mobilePhone": "string",
      "phone": "string",
      "showOnLogBook": true,
      "smsMarketing": true,
      "state": "string",
      "subdivision": "string",
      "type": "string",
      "userDefinedFields": [
        {
          "caption": "string",
          "description": "string",
          "fieldNum": 1,
          "show": true,
          "tableName": "Ava Chen",
          "type": "string",
          "value": "string"
        }
      ],
      "zip": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountType` | string |  |
| `active` | boolean |  |
| `address` | string |  |
| `address2` | string |  |
| `alternatePhone` | string |  |
| `billToID` | number |  |
| `branch` | string |  |
| `branchID` | number |  |
| `city` | string |  |
| `company` | string |  |
| `doNotGeocode` | boolean |  |
| `email` | string |  |
| `firstName` | string |  |
| `internalIdentifier` | string |  |
| `lastName` | string |  |
| `latitude` | number |  |
| `locationCode` | string |  |
| `locationID` | number |  |
| `longitude` | number |  |
| `mobilePhone` | string |  |
| `phone` | string |  |
| `showOnLogBook` | boolean |  |
| `smsMarketing` | boolean |  |
| `state` | string |  |
| `subdivision` | string |  |
| `type` | string |  |
| `userDefinedFields[].caption` | string |  |
| `userDefinedFields[].description` | string |  |
| `userDefinedFields[].fieldNum` | number |  |
| `userDefinedFields[].show` | boolean |  |
| `userDefinedFields[].tableName` | string |  |
| `userDefinedFields[].type` | string |  |
| `userDefinedFields[].value` | string |  |
| `zip` | string |  |

## Native endpoint

Through the native PestPac API, this operation is `GET Locations/:locationId/unpaidInvoices` (base URL `https://api.workwave.com/pestpac/v1/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-unpaid-invoices-by-location-id.md) for the provider-specific parameters and requirements.

