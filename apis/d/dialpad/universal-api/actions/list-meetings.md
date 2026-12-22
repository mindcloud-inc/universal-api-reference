# Dialpad: List Meetings

Retrieves meetings for a specific Dialpad user.

```
POST https://connect.mindcloud.co/v2/universal/apps/dialpad/actions/list-meetings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dialpad `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dialpad/actions/list-meetings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": "6236728822472704",
    "startDatetime": "2026-03-01T00:00:00Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dialpad/actions/list-meetings/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": "6236728822472704",
      "startDatetime": "2026-03-01T00:00:00Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | number | yes | The Dialpad user's id. Example: `6236728822472704`. |
| `startDatetime` | date | yes | The meeting's start time (UTC seconds-since-epoch timestamp). Example: `2026-03-01T00:00:00Z`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `endDatetime` | date | no | The meeting's end time (UTC seconds-since-epoch timestamp). Example: `2026-03-31T23:59:59Z`. |
| `cursor` | string | no | A token used to return the next page of a previous request. Use the cursor provided in the previous response. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "callOut": true,
      "dialInNumber": "string",
      "duration": 1,
      "endDatetime": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "instanceId": "string",
      "isModerated": true,
      "meetingType": "string",
      "meetingUrl": "https://example.com",
      "organizerPin": "string",
      "participantPin": "string",
      "participantsInfo": [
        {
          "callInMethod": "string",
          "displayName": "Ava Chen",
          "email": "ava@example.com",
          "isOrganizer": true,
          "name": "Ava Chen",
          "phone": "string",
          "phoneNumber": "string",
          "talkTime": 1
        }
      ],
      "recurrence": "string",
      "recurrenceEndDate": "2026-05-07T12:00:00.000Z",
      "startDatetime": "2026-05-07T12:00:00.000Z",
      "timezone": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `callOut` | boolean |  |
| `dialInNumber` | string |  |
| `duration` | number |  |
| `endDatetime` | date |  |
| `id` | string |  |
| `instanceId` | string |  |
| `isModerated` | boolean |  |
| `meetingType` | string |  |
| `meetingUrl` | string |  |
| `organizerPin` | string |  |
| `participantPin` | string |  |
| `participantsInfo[].callInMethod` | string |  |
| `participantsInfo[].displayName` | string |  |
| `participantsInfo[].email` | string |  |
| `participantsInfo[].isOrganizer` | boolean |  |
| `participantsInfo[].name` | string |  |
| `participantsInfo[].phone` | string |  |
| `participantsInfo[].phoneNumber` | string |  |
| `participantsInfo[].talkTime` | number |  |
| `recurrence` | string |  |
| `recurrenceEndDate` | date |  |
| `startDatetime` | date |  |
| `timezone` | string |  |
| `title` | string |  |

## Native endpoint

Through the native Dialpad API, this operation is `GET /meetings` (base URL `https://dialpad.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-meetings.md) for the provider-specific parameters and requirements.

