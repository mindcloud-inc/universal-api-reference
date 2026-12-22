# Finnish Railway Traffic: List passenger information messages updated after date

Retrieves passenger information messages updated after a date in Finnish Railway Traffic.

```
POST https://connect.mindcloud.co/v2/universal/apps/finnishRailwayTraffic/actions/list-passenger-information-messages-updated-after-date/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Finnish Railway Traffic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finnishRailwayTraffic/actions/list-passenger-information-messages-updated-after-date/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "date": "2026-05-07T12:00:00.000Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/finnishRailwayTraffic/actions/list-passenger-information-messages-updated-after-date/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "date": "2026-05-07T12:00:00.000Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `date` | date | yes | Departure date used by Digitraffic for the passenger information update lookup. Use ISO date format YYYY-MM-DD. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "audio": {},
      "id": "string",
      "stations": [
        "string"
      ],
      "trainDepartureDate": "2026-05-07T12:00:00.000Z",
      "trainNumber": 1,
      "version": 1,
      "video": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `audio` | object |  |
| `id` | string |  |
| `stations` | array<string> |  |
| `trainDepartureDate` | date |  |
| `trainNumber` | number |  |
| `version` | number |  |
| `video` | object |  |

## Native endpoint

Through the native Finnish Railway Traffic API, this operation is `GET /api/v1/passenger-information/updated-after/:date` (base URL `https://rata.digitraffic.fi`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-passenger-information-messages-updated-after-date.md) for the provider-specific parameters and requirements.

