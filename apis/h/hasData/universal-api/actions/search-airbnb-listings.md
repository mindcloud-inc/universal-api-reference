# HasData: Search Airbnb Listings

Retrieves Airbnb listings from HasData.

```
POST https://connect.mindcloud.co/v2/universal/apps/hasData/actions/search-airbnb-listings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HasData `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hasData/actions/search-airbnb-listings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "checkIn": "string",
    "location": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hasData/actions/search-airbnb-listings/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "checkIn": "string",
      "location": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `checkIn` | string | yes | Check-in date in YYYY-MM-DD format. |
| `checkOut` | string | no | Check-out date in YYYY-MM-DD format. |
| `location` | string | yes | Location to search for Airbnb listings. |
| `nextPageToken` | string | no | Token for the next page of Airbnb listings. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "pagination": {},
      "properties": [
        {}
      ],
      "requestMetadata": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `pagination` | object |  |
| `properties` | array<object> |  |
| `requestMetadata` | object |  |

## Native endpoint

Through the native HasData API, this operation is `GET /scrape/airbnb/listing` (base URL `https://api.hasdata.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-airbnb-listings.md) for the provider-specific parameters and requirements.

