# AddCal: Delete Event RSVP

Deletes an RSVP from a specific AddCal event.

```
POST https://connect.mindcloud.co/v2/universal/apps/addCal/actions/delete-event-rsvp/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AddCal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/addCal/actions/delete-event-rsvp/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/addCal/actions/delete-event-rsvp/run', {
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

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native AddCal API returns.

## Native endpoint

Through the native AddCal API, this operation is `DELETE /calendars/:calendar_public_id/events/:event_public_id/rsvps/:public_id` (base URL `https://addcal.co/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-event-rsvp.md) for the provider-specific parameters and requirements.

