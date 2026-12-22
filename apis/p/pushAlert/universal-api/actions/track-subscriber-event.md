# PushAlert: Track Subscriber Event



```
POST https://connect.mindcloud.co/v2/universal/apps/pushAlert/actions/track-subscriber-event/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PushAlert `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pushAlert/actions/track-subscriber-event/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "subscriber": "string",
    "eventCategory": "string",
    "eventAction": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pushAlert/actions/track-subscriber-event/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "subscriber": "string",
      "eventCategory": "string",
      "eventAction": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `subscriber` | string | yes | Subscriber ID that triggered the event. |
| `eventCategory` | string | yes | Object or page that was interacted with. |
| `eventAction` | string | yes | Type of interaction. |
| `eventLabel` | string | no | Optional label for categorizing the event. |
| `eventValue` | string | no | Optional numeric value associated with the event. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "msg": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `msg` | string | Provider message returned for the event tracking request. |
| `success` | boolean | Whether the subscriber event was tracked successfully. |

## Native endpoint

Through the native PushAlert API, this operation is `POST /rest/v2/web-push/track/event` (base URL `https://api.pushalert.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/track-subscriber-event.md) for the provider-specific parameters and requirements.

