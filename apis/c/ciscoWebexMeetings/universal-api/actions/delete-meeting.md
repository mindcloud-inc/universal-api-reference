# Cisco Webex Meetings: Delete a Meeting

Deletes an existing meeting from Cisco Webex Meetings.

```
POST https://connect.mindcloud.co/v2/universal/apps/ciscoWebexMeetings/actions/delete-meeting/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cisco Webex Meetings `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ciscoWebexMeetings/actions/delete-meeting/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "meetingId": "25bbf831-5be9-4c25-b4b0-9b592c8a086b"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ciscoWebexMeetings/actions/delete-meeting/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "meetingId": "25bbf831-5be9-4c25-b4b0-9b592c8a086b"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `meetingId` | string | yes | Unique identifier for the meeting to delete. Example: `25bbf831-5be9-4c25-b4b0-9b592c8a086b`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Cisco Webex Meetings API returns.

## Native endpoint

Through the native Cisco Webex Meetings API, this operation is `DELETE /meetings/:meetingId` (base URL `https://webexapis.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-meeting.md) for the provider-specific parameters and requirements.

