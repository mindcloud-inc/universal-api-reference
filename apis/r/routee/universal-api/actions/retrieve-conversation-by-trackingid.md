# Routee: Retrieve Conversation by TrackingId

Retrieves conversation by tracking ID from Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-conversation-by-trackingid/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-conversation-by-trackingid/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "conversationTrackingId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-conversation-by-trackingid/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "conversationTrackingId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `conversationTrackingId` | string | yes | The tracking id of the conversation which includes the dialPlan. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "direction": "string",
      "from": "string",
      "recordings": [
        [
          {}
        ]
      ],
      "to": {
        "phone": "string"
      },
      "trackingId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `direction` | string |  |
| `from` | string |  |
| `recordings[]` | array<object> |  |
| `recordings[].conversationTrackingId` | string |  |
| `recordings[].duration` | number |  |
| `recordings[].end` | string |  |
| `recordings[].from` | string |  |
| `recordings[].start` | string |  |
| `recordings[].to` | string |  |
| `recordings[].trackingId` | string |  |
| `recordings[].url` | string |  |
| `recordings[].voiceTrackingIds[]` | array<string> |  |
| `to` | object |  |
| `to.phone` | string |  |
| `trackingId` | string |  |

## Native endpoint

Through the native Routee API, this operation is `GET /voice/conversation/:conversationTrackingId` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-conversation-by-trackingid.md) for the provider-specific parameters and requirements.

