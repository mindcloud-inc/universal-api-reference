# CodeQR - Link and QR Analytics: List Events

Retrieves events from CodeQR.

```
POST https://connect.mindcloud.co/v2/universal/apps/codeQRLinkAndQRAnalytics/actions/list-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CodeQR - Link and QR Analytics `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/codeQRLinkAndQRAnalytics/actions/list-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/codeQRLinkAndQRAnalytics/actions/list-events/run', {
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
| `event` | string | no | The type of event to retrieve. Default: `clicks`. |
| `interval` | string | no | The interval to retrieve events for. Default: `24h`. |
| `page` | number | no | The page number for events pagination. Default: `1`. |
| `limit` | number | no | The number of events to return. Default: `100`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "click": {},
      "customer": {},
      "event": "string",
      "eventId": "string",
      "eventName": "Ava Chen",
      "link": {},
      "sale": {},
      "timestamp": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `click` | object |  |
| `customer` | object |  |
| `event` | string |  |
| `eventId` | string |  |
| `eventName` | string |  |
| `link` | object |  |
| `sale` | object |  |
| `timestamp` | date |  |

## Native endpoint

Through the native CodeQR - Link and QR Analytics API, this operation is `GET /events` (base URL `https://api.codeqr.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-events.md) for the provider-specific parameters and requirements.

