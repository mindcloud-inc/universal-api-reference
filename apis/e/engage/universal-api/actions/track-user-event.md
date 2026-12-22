# Engage: Track User Event

Tracks a user event in Engage.

```
POST https://connect.mindcloud.co/v2/universal/apps/engage/actions/track-user-event/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Engage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/engage/actions/track-user-event/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "event": "string",
    "uid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/engage/actions/track-user-event/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "event": "string",
      "uid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `event` | string | yes | The event title. |
| `properties` | object | no | Additional event properties as an object. |
| `timestamp` | string | no | Timestamp of the event. |
| `uid` | string | yes | The user ID from your application. |
| `value` | string | no | The event value. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `status` | string | Status returned after the event is accepted. |

## Native endpoint

Through the native Engage API, this operation is `POST /users/:uid/events` (base URL `https://api.engage.so/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/track-user-event.md) for the provider-specific parameters and requirements.

