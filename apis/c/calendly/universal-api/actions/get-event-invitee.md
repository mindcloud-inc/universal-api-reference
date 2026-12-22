# Calendly: Get Event Invitee

Retrieves an invitee for a Calendly event.

```
POST https://connect.mindcloud.co/v2/universal/apps/calendly/actions/get-event-invitee/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Calendly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/calendly/actions/get-event-invitee/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "event_uuid": "string",
    "invitee_uuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/calendly/actions/get-event-invitee/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "event_uuid": "string",
      "invitee_uuid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `event_uuid` | string | yes | Scheduled event UUID. |
| `invitee_uuid` | string | yes | Invitee UUID. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Calendly API returns.

## Native endpoint

Through the native Calendly API, this operation is `GET /scheduled_events/:event_uuid/invitees/:invitee_uuid` (base URL `https://api.calendly.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-event-invitee.md) for the provider-specific parameters and requirements.

