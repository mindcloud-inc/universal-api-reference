# Open Brewery DB: Search Breweries

Finds breweries in Open Brewery DB by search term.

```
POST https://connect.mindcloud.co/v2/universal/apps/openBreweryDB/actions/search-breweries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Open Brewery DB `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openBreweryDB/actions/search-breweries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openBreweryDB/actions/search-breweries/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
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
| `query` | string | yes | Search term to match against brewery names. Supports partial, case-insensitive matches. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address_1": "string",
      "address_2": "string",
      "address_3": "string",
      "brewery_type": "string",
      "city": "string",
      "country": "string",
      "id": "string",
      "latitude": 1,
      "longitude": 1,
      "name": "Ava Chen",
      "phone": "string",
      "postal_code": "string",
      "state": "string",
      "state_province": "string",
      "street": "string",
      "website_url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address_1` | string | Primary street address. |
| `address_2` | string | Secondary address line. |
| `address_3` | string | Third address line. |
| `brewery_type` | string | Type of brewery. |
| `city` | string | City name. |
| `country` | string | Country name. |
| `id` | string | Unique identifier for the brewery. |
| `latitude` | number | Latitude coordinate. |
| `longitude` | number | Longitude coordinate. |
| `name` | string | Brewery name. |
| `phone` | string | Contact phone number. |
| `postal_code` | string | Postal or ZIP code. |
| `state` | string | Deprecated state value. |
| `state_province` | string | State or province. |
| `street` | string | Deprecated street address value. |
| `website_url` | string | Brewery website URL. |

## Native endpoint

Through the native Open Brewery DB API, this operation is `GET /breweries/search` (base URL `https://api.openbrewerydb.org/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-breweries.md) for the provider-specific parameters and requirements.

