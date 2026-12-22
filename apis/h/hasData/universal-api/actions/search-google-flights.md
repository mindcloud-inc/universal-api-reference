# HasData: Search Google Flights

Retrieves Google Flights results from HasData.

```
POST https://connect.mindcloud.co/v2/universal/apps/hasData/actions/search-google-flights/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HasData `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hasData/actions/search-google-flights/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "arrivalId": "string",
    "departureId": "string",
    "outboundDate": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hasData/actions/search-google-flights/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "arrivalId": "string",
      "departureId": "string",
      "outboundDate": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `arrivalId` | string | yes | Arrival airport IATA code or location kgmid. |
| `departureId` | string | yes | Departure airport IATA code or location kgmid. |
| `outboundDate` | string | yes | Outbound travel date in YYYY-MM-DD format. |
| `returnDate` | string | no | Return travel date in YYYY-MM-DD format. |
| `type` | string | no | Flight type such as roundTrip or oneWay. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "airports": [
        {}
      ],
      "bestFlights": [
        {}
      ],
      "otherFlights": [
        {}
      ],
      "priceInsights": {},
      "requestMetadata": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `airports` | array<object> |  |
| `bestFlights` | array<object> |  |
| `otherFlights` | array<object> |  |
| `priceInsights` | object |  |
| `requestMetadata` | object |  |

## Native endpoint

Through the native HasData API, this operation is `GET /scrape/google/flights` (base URL `https://api.hasdata.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-google-flights.md) for the provider-specific parameters and requirements.

