# SmartSurvey: List Survey Invitation Responses

Retrieves responses for a SmartSurvey invitation.

```
POST https://connect.mindcloud.co/v2/universal/apps/smartSurvey/actions/list-survey-invitation-responses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SmartSurvey `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartSurvey/actions/list-survey-invitation-responses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "surveyId": 1,
    "invitationId": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartSurvey/actions/list-survey-invitation-responses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "surveyId": 1,
      "invitationId": 1
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `surveyId` | number | yes | The survey id whose Invitation you are querying |
| `invitationId` | number | yes | The invitation id whose responses you are querying |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `status` | number | no | Filter responses by status. Possible values: 0=All, 1=Sent, 2=Queued, 3=Completed, 4=Pending, 5=Failed, 6=Opened, 7=Viewed, 8=OptedOut, 9=Deleted |

## Response

```json
{
  "success": true,
  "data": [
    {
      "anon": true,
      "bounced": true,
      "email": "ava@example.com",
      "ended_survey": "2026-05-07T12:00:00.000Z",
      "failed": true,
      "failure_reason": "string",
      "id": 1,
      "ip_address": "string",
      "name": "Ava Chen",
      "opened": true,
      "opted_out": true,
      "reminder_sent": true,
      "responded": true,
      "response_id": 1,
      "sent": true,
      "started_survey": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "status_code": "string",
      "viewed": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `anon` | boolean |  |
| `bounced` | boolean |  |
| `email` | string |  |
| `ended_survey` | date |  |
| `failed` | boolean |  |
| `failure_reason` | string |  |
| `id` | number |  |
| `ip_address` | string |  |
| `name` | string |  |
| `opened` | boolean |  |
| `opted_out` | boolean |  |
| `reminder_sent` | boolean |  |
| `responded` | boolean |  |
| `response_id` | number |  |
| `sent` | boolean |  |
| `started_survey` | date |  |
| `status` | string |  |
| `status_code` | string |  |
| `viewed` | boolean |  |

## Native endpoint

Through the native SmartSurvey API, this operation is `GET /surveys/{surveyId}/invitations/{invitationId}/list` (base URL `https://api.smartsurvey.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-survey-invitation-responses.md) for the provider-specific parameters and requirements.

