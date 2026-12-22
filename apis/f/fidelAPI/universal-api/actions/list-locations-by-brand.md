# Fidel API: List Locations by Brand

Retrieves locations for a brand in Fidel API.

```
POST https://connect.mindcloud.co/v2/universal/apps/fidelAPI/actions/list-locations-by-brand/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fidel API `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fidelAPI/actions/list-locations-by-brand/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "brandId": "string",
    "programId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fidelAPI/actions/list-locations-by-brand/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "brandId": "string",
      "programId": "string"
    },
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
| `brandId` | string | yes |  |
| `programId` | string | yes | Program ID to search on. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountId": "string",
      "active": true,
      "activeDate": "2026-05-07T12:00:00.000Z",
      "address": "string",
      "amex": {
        "auth": true,
        "clearing": true,
        "status": "string"
      },
      "brandId": "string",
      "city": "string",
      "countryCode": "string",
      "created": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "geolocation": {
        "latitude": 1,
        "longitude": 1
      },
      "id": "string",
      "live": true,
      "mastercard": {
        "auth": true,
        "clearing": true,
        "status": "string"
      },
      "postcode": "string",
      "preonboard": true,
      "programId": "string",
      "timezone": "string",
      "updated": "2026-05-07T12:00:00.000Z",
      "visa": {
        "auth": true,
        "clearing": true,
        "status": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | string |  |
| `active` | boolean |  |
| `activeDate` | date |  |
| `address` | string |  |
| `amex.auth` | boolean |  |
| `amex.clearing` | boolean |  |
| `amex.status` | string |  |
| `brandId` | string |  |
| `city` | string |  |
| `countryCode` | string |  |
| `created` | date |  |
| `currency` | string |  |
| `geolocation.latitude` | number |  |
| `geolocation.longitude` | number |  |
| `id` | string |  |
| `live` | boolean |  |
| `mastercard.auth` | boolean |  |
| `mastercard.clearing` | boolean |  |
| `mastercard.status` | string |  |
| `postcode` | string |  |
| `preonboard` | boolean |  |
| `programId` | string |  |
| `timezone` | string |  |
| `updated` | date |  |
| `visa.auth` | boolean |  |
| `visa.clearing` | boolean |  |
| `visa.status` | string |  |

## Native endpoint

Through the native Fidel API API, this operation is `GET /brands/:brandId/programs/:programId/locations` (base URL `https://api.fidel.uk/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-locations-by-brand.md) for the provider-specific parameters and requirements.

