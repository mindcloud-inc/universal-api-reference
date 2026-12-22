# RentCast: Search Rental Listings

Finds rental listings in RentCast by address or area.

```
POST https://connect.mindcloud.co/v2/universal/apps/rentCast/actions/search-rental-listings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RentCast `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rentCast/actions/search-rental-listings/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rentCast/actions/search-rental-listings/run', {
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
| `city` | string | no | The city to search for rental listings in. |
| `state` | string | no | The 2-letter state abbreviation used with city to search for rental listings. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `address` | string | no | A full street address, optionally combined with radius to search nearby rental listings. |
| `zipCode` | string | no | The 5-digit zip code used to search for rental listings in a specific area. |
| `latitude` | number | no | Latitude of the circular search area when searching by coordinates. |
| `longitude` | number | no | Longitude of the circular search area when searching by coordinates. |
| `radius` | number | no | Radius in miles used with address or coordinates to search within a circular area. |
| `status` | list<string> | no | The listing status to match. One of: `Active`, `Inactive`. |
| `includeTotalCount` | boolean | no | When enabled, RentCast returns the total number of matching rental listings in the X-Total-Count response header. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addressLine1": "string",
      "addressLine2": "string",
      "bathrooms": 1,
      "bedrooms": 1,
      "city": "string",
      "county": "string",
      "countyFips": "string",
      "createdDate": "2026-05-07T12:00:00.000Z",
      "daysOnMarket": 1,
      "formattedAddress": "string",
      "history": {},
      "id": "string",
      "lastSeenDate": "2026-05-07T12:00:00.000Z",
      "latitude": 1,
      "listedDate": "2026-05-07T12:00:00.000Z",
      "listingAgent": {},
      "listingOffice": {},
      "listingType": "string",
      "longitude": 1,
      "lotSize": 1,
      "mlsName": "Ava Chen",
      "mlsNumber": "string",
      "price": 1,
      "propertyType": "string",
      "removedDate": "2026-05-07T12:00:00.000Z",
      "squareFootage": 1,
      "state": "string",
      "stateFips": "string",
      "status": "string",
      "yearBuilt": 1,
      "zipCode": "string"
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
| `bathrooms` | number |  |
| `bedrooms` | number |  |
| `city` | string |  |
| `county` | string |  |
| `countyFips` | string |  |
| `createdDate` | date |  |
| `daysOnMarket` | number |  |
| `formattedAddress` | string |  |
| `history` | object |  |
| `id` | string |  |
| `lastSeenDate` | date |  |
| `latitude` | number |  |
| `listedDate` | date |  |
| `listingAgent` | object |  |
| `listingOffice` | object |  |
| `listingType` | string |  |
| `longitude` | number |  |
| `lotSize` | number |  |
| `mlsName` | string |  |
| `mlsNumber` | string |  |
| `price` | number |  |
| `propertyType` | string |  |
| `removedDate` | date |  |
| `squareFootage` | number |  |
| `state` | string |  |
| `stateFips` | string |  |
| `status` | string |  |
| `yearBuilt` | number |  |
| `zipCode` | string |  |

## Native endpoint

Through the native RentCast API, this operation is `GET /listings/rental/long-term` (base URL `https://api.rentcast.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-rental-listings.md) for the provider-specific parameters and requirements.

