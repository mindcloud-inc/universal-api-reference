# Finnish Railway Traffic: List active passenger information messages

Retrieves active passenger information messages from Finnish Railway Traffic.

```
POST https://connect.mindcloud.co/v2/universal/apps/finnishRailwayTraffic/actions/list-active-passenger-information-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Finnish Railway Traffic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finnishRailwayTraffic/actions/list-active-passenger-information-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/finnishRailwayTraffic/actions/list-active-passenger-information-messages/run', {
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

Through the native Finnish Railway Traffic API, this operation is `GET /api/v1/passenger-information/active` (base URL `https://rata.digitraffic.fi`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-active-passenger-information-messages.md) for the provider-specific parameters and requirements.

