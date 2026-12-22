# Ship24: Get Tracker Results By Client Tracker ID

Retrieves tracking results by client tracker ID in Ship24.

```
POST https://connect.mindcloud.co/v2/universal/apps/ship24/actions/get-tracker-results-by-client-tracker-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ship24 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ship24/actions/get-tracker-results-by-client-tracker-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "trackerId": "3fa99515-3ca0-4901-85bb-056ee016799b"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ship24/actions/get-tracker-results-by-client-tracker-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "trackerId": "3fa99515-3ca0-4901-85bb-056ee016799b"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `trackerId` | string | yes | Your own client tracker ID value used to look up the tracker. Example: `3fa99515-3ca0-4901-85bb-056ee016799b`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "events": [
        {}
      ],
      "shipment": {},
      "statistics": {},
      "tracker": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `events` | array<object> | Tracking events for the shipment. |
| `shipment` | object | Shipment summary returned by Ship24. |
| `statistics` | object | Shipment milestone timestamps and tracking statistics. |
| `tracker` | object | Tracker metadata for the tracked shipment. |

## Native endpoint

Through the native Ship24 API, this operation is `GET /public/v1/trackers/:trackerId/results` (base URL `https://api.ship24.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-tracker-results-by-client-tracker-id.md) for the provider-specific parameters and requirements.

