# CoachAccountable: Rewind Course Participant

Rewinds a course participant in CoachAccountable.

```
POST https://connect.mindcloud.co/v2/universal/apps/coachAccountable/actions/rewind-course-participant/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CoachAccountable `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coachAccountable/actions/rewind-course-participant/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "courseParticipantId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coachAccountable/actions/rewind-course-participant/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "courseParticipantId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `courseParticipantId` | number | yes | The ID of the Participant to be rewound. |
| `days` | number | no | How many days to rewind? Must be 1 or greater. |
| `deleteItems` | boolean | no | Should Course items during the rewind period be deleted from this participant, so that they may be newly dispatched as the Course progresses the next time around? Default: `false`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native CoachAccountable API returns.

## Native endpoint

Through the native CoachAccountable API, this operation is `POST /` (base URL `https://www.coachaccountable.com/API`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/rewind-course-participant.md) for the provider-specific parameters and requirements.

