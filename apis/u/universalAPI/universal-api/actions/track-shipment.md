# Universal API: Track Shipment

Retrieves tracking statuses for a shipment from Universal API.

```
POST https://connect.mindcloud.co/v2/universal/apps/universalAPI/actions/track-shipment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Universal API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/universalAPI/actions/track-shipment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "trackingId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/universalAPI/actions/track-shipment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "trackingId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `trackingId` | string | yes | Shipment tracking ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "location": "string",
      "status": "string",
      "timestamp": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `location` | string |  |
| `status` | string |  |
| `timestamp` | date |  |

## Native endpoint

Through the native Universal API API, this operation is `GET /api/shipment/track/id/{trackingId}/statuses` (base URL `https://api.prod.universalapi.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/track-shipment.md) for the provider-specific parameters and requirements.

