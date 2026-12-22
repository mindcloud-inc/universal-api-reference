# Cisco Webex Meetings: List Meeting Transcripts

Retrieves meeting transcripts from Cisco Webex Meetings.

```
POST https://connect.mindcloud.co/v2/universal/apps/ciscoWebexMeetings/actions/list-meeting-transcripts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cisco Webex Meetings `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ciscoWebexMeetings/actions/list-meeting-transcripts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ciscoWebexMeetings/actions/list-meeting-transcripts/run', {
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

```json
{
  "success": true,
  "data": [
    {
      "items": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `items[]` | array<object> | List of meeting transcripts returned by the Webex transcripts endpoint. |

## Native endpoint

Through the native Cisco Webex Meetings API, this operation is `GET /meetingTranscripts` (base URL `https://webexapis.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-meeting-transcripts.md) for the provider-specific parameters and requirements.

