# Zillow Zestimates: List zestimates

Retrieves current property, rental, and foreclosure Zestimates from Zillow.

```
POST https://connect.mindcloud.co/v2/universal/apps/zillowZestimates/actions/list-zestimates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zillow Zestimates `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zillowZestimates/actions/list-zestimates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zillowZestimates/actions/list-zestimates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `address` | string | no | Street address to look up a Zestimate for a property. Default: `123 Main Street`. |
| `zpidIn` | string | no | Comma-separated list of Zillow property IDs to look up. Accepts multiple values in one string, delimited by `,`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "BridgeModificationTimestamp": "2026-05-07T12:00:00.000Z",
      "city": "string",
      "highPercent": 1,
      "houseNumber": "string",
      "id": "string",
      "Latitude": 1,
      "Longitude": 1,
      "lowPercent": 1,
      "postalCode": "string",
      "rentalHighPercent": 1,
      "rentalLowPercent": 1,
      "rentalTimestamp": "2026-05-07T12:00:00.000Z",
      "rentalZestimate": 1,
      "state": "string",
      "streetName": "Ava Chen",
      "streetSuffix": "string",
      "timestamp": "2026-05-07T12:00:00.000Z",
      "unitNumber": "string",
      "zestimate": 1,
      "zillowUrl": "https://example.com",
      "zpid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string |  |
| `BridgeModificationTimestamp` | date |  |
| `city` | string |  |
| `highPercent` | number |  |
| `houseNumber` | string |  |
| `id` | string |  |
| `Latitude` | number |  |
| `Longitude` | number |  |
| `lowPercent` | number |  |
| `postalCode` | string |  |
| `rentalHighPercent` | number |  |
| `rentalLowPercent` | number |  |
| `rentalTimestamp` | date |  |
| `rentalZestimate` | number |  |
| `state` | string |  |
| `streetName` | string |  |
| `streetSuffix` | string |  |
| `timestamp` | date |  |
| `unitNumber` | string |  |
| `zestimate` | number |  |
| `zillowUrl` | string |  |
| `zpid` | string |  |

## Native endpoint

Through the native Zillow Zestimates API, this operation is `GET /zestimates_v2/zestimates` (base URL `https://api.bridgedataoutput.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-zestimates.md) for the provider-specific parameters and requirements.

