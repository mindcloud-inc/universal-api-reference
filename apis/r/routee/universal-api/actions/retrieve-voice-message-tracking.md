# Routee: Retrieve Voice Message Tracking

Retrieves voice message tracking from Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-voice-message-tracking/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-voice-message-tracking/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "messageTrackingId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-voice-message-tracking/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "messageTrackingId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `messageTrackingId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "applicationName": "Ava Chen",
      "campaign": "string",
      "chargeInterval": 1,
      "country": "string",
      "direction": "string",
      "duration": 1,
      "from": "string",
      "groups": [
        [
          "string"
        ]
      ],
      "message": {
        "gender": "string",
        "language": "string",
        "text": "string"
      },
      "messageId": "string",
      "originatingService": "string",
      "price": 1,
      "recordings": [
        [
          "string"
        ]
      ],
      "status": {
        "date": "string",
        "status": "string"
      },
      "to": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `applicationName` | string |  |
| `campaign` | string |  |
| `chargeInterval` | number |  |
| `country` | string |  |
| `direction` | string |  |
| `duration` | number |  |
| `from` | string |  |
| `groups[]` | array<string> |  |
| `message` | object |  |
| `message.gender` | string |  |
| `message.language` | string |  |
| `message.text` | string |  |
| `messageId` | string |  |
| `originatingService` | string |  |
| `price` | number |  |
| `recordings[]` | array |  |
| `status` | object |  |
| `status.date` | string |  |
| `status.status` | string |  |
| `to` | string |  |

## Native endpoint

Through the native Routee API, this operation is `GET /voice/tracking/:messageTrackingId` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-voice-message-tracking.md) for the provider-specific parameters and requirements.

