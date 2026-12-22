# RentCast: Get Property Record by ID

Retrieves a property record from RentCast by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/rentCast/actions/get-property-record-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RentCast `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rentCast/actions/get-property-record-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rentCast/actions/get-property-record-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The RentCast property record ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addressLine1": "string",
      "addressLine2": "string",
      "assessorID": "string",
      "bathrooms": 1,
      "bedrooms": 1,
      "city": "string",
      "county": "string",
      "countyFips": "string",
      "features": {},
      "formattedAddress": "string",
      "history": {},
      "id": "string",
      "lastSaleDate": "2026-05-07T12:00:00.000Z",
      "latitude": 1,
      "legalDescription": "string",
      "longitude": 1,
      "lotSize": 1,
      "owner": {},
      "ownerOccupied": true,
      "propertyTaxes": {},
      "propertyType": "string",
      "squareFootage": 1,
      "state": "string",
      "stateFips": "string",
      "subdivision": "string",
      "taxAssessments": {},
      "yearBuilt": 1,
      "zipCode": "string",
      "zoning": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addressLine1` | string |  |
| `addressLine2` | string |  |
| `assessorID` | string |  |
| `bathrooms` | number |  |
| `bedrooms` | number |  |
| `city` | string |  |
| `county` | string |  |
| `countyFips` | string |  |
| `features` | object |  |
| `formattedAddress` | string |  |
| `history` | object |  |
| `id` | string |  |
| `lastSaleDate` | date |  |
| `latitude` | number |  |
| `legalDescription` | string |  |
| `longitude` | number |  |
| `lotSize` | number |  |
| `owner` | object |  |
| `ownerOccupied` | boolean |  |
| `propertyTaxes` | object |  |
| `propertyType` | string |  |
| `squareFootage` | number |  |
| `state` | string |  |
| `stateFips` | string |  |
| `subdivision` | string |  |
| `taxAssessments` | object |  |
| `yearBuilt` | number |  |
| `zipCode` | string |  |
| `zoning` | string |  |

## Native endpoint

Through the native RentCast API, this operation is `GET /properties/:id` (base URL `https://api.rentcast.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-property-record-by-id.md) for the provider-specific parameters and requirements.

