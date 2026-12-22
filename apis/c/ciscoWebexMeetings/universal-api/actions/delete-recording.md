# Cisco Webex Meetings: Delete a Recording

Deletes an existing recording from Cisco Webex Meetings.

```
POST https://connect.mindcloud.co/v2/universal/apps/ciscoWebexMeetings/actions/delete-recording/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cisco Webex Meetings `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ciscoWebexMeetings/actions/delete-recording/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "recordingId": "b9b32f86-e0d2-451e-9ef6-3f91a8ca9c60"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ciscoWebexMeetings/actions/delete-recording/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "recordingId": "b9b32f86-e0d2-451e-9ef6-3f91a8ca9c60"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `recordingId` | string | yes | Unique identifier for the recording to delete. Example: `b9b32f86-e0d2-451e-9ef6-3f91a8ca9c60`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Cisco Webex Meetings API returns.

## Native endpoint

Through the native Cisco Webex Meetings API, this operation is `DELETE /recordings/:recordingId` (base URL `https://webexapis.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-recording.md) for the provider-specific parameters and requirements.

