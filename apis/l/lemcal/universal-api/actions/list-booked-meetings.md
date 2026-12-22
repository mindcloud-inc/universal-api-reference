# Lemcal: List Booked Meetings

Retrieves your booked meetings from Lemcal.

```
POST https://connect.mindcloud.co/v2/universal/apps/lemcal/actions/list-booked-meetings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lemcal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lemcal/actions/list-booked-meetings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lemcal/actions/list-booked-meetings/run', {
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
| `meetingTypeId` | string | no | Filter meetings by a specific meeting type ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "attendees": [
        {}
      ],
      "attendeeTimezone": "string",
      "createdAt": "string",
      "end": "string",
      "eventId": "string",
      "leadId": "string",
      "meetingTypeId": "string",
      "providedInfos": "string",
      "start": "string",
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string |  |
| `attendees` | array<object> |  |
| `attendeeTimezone` | string |  |
| `createdAt` | string |  |
| `end` | string |  |
| `eventId` | string |  |
| `leadId` | string |  |
| `meetingTypeId` | string |  |
| `providedInfos` | string |  |
| `start` | string |  |
| `userId` | string |  |

## Native endpoint

Through the native Lemcal API, this operation is `GET /meetings` (base URL `https://api.lemcal.com/api/lemcal`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-booked-meetings.md) for the provider-specific parameters and requirements.

