# CoachAccountable: List Course Group Participants

Retrieves course group participants from CoachAccountable.

```
POST https://connect.mindcloud.co/v2/universal/apps/coachAccountable/actions/list-course-group-participants/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CoachAccountable `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coachAccountable/actions/list-course-group-participants/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "courseId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coachAccountable/actions/list-course-group-participants/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "courseId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `courseId` | number | yes | The ID of the Course whose Participants are to be gotten. |
| `groupId` | number | no | Optionally filter by ID of the Group for whom Participations are to be gotten. |
| `includeCompleted` | boolean | no | Include Participants whose Course timeline progression has already been completed. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dateCompleted": "2026-05-07T12:00:00.000Z",
      "dayOf": 1,
      "groupName": "Ava Chen",
      "ID": 1,
      "includedMembers": [
        {
          "ClientID": 1,
          "clientName": "Ava Chen"
        }
      ],
      "isComplete": true,
      "isPaused": true,
      "startDate": "2026-05-07T12:00:00.000Z",
      "unpauseDate": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dateCompleted` | date |  |
| `dayOf` | number |  |
| `groupName` | string |  |
| `ID` | number |  |
| `includedMembers` | array<object> |  |
| `includedMembers[].ClientID` | number |  |
| `includedMembers[].clientName` | string |  |
| `isComplete` | boolean |  |
| `isPaused` | boolean |  |
| `startDate` | date |  |
| `unpauseDate` | date |  |

## Native endpoint

Through the native CoachAccountable API, this operation is `POST /` (base URL `https://www.coachaccountable.com/API`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-course-group-participants.md) for the provider-specific parameters and requirements.

