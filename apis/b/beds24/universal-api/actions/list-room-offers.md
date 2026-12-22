# Beds24: List Room Offers

Retrieves room offers from Beds24 by stay criteria.

```
POST https://connect.mindcloud.co/v2/universal/apps/beds24/actions/list-room-offers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Beds24 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/beds24/actions/list-room-offers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "arrival": "string",
    "departure": "string",
    "numAdults": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/beds24/actions/list-room-offers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "arrival": "string",
      "departure": "string",
      "numAdults": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `arrival` | string | yes | Offer search arrival date in YYYY-MM-DD format. |
| `departure` | string | yes | Offer search departure date in YYYY-MM-DD format. |
| `numAdults` | number | yes | Number of adults for the offer search. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "offers": [
        {}
      ],
      "propertyId": 1,
      "roomId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `offers` | array<object> | Calculated offers returned for the search criteria. |
| `propertyId` | number | Beds24 property ID the offer belongs to. |
| `roomId` | number | Beds24 room ID the offer belongs to. |

## Native endpoint

Through the native Beds24 API, this operation is `GET /inventory/rooms/offers` (base URL `https://beds24.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-room-offers.md) for the provider-specific parameters and requirements.

