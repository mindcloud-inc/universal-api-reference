# Zoho Meeting: Update Webinar

Updates an existing webinar in Zoho Meeting.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoMeeting/actions/update-webinar/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Meeting `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoMeeting/actions/update-webinar/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": "{{credentials.organizationId}}",
    "webinarKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoMeeting/actions/update-webinar/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationId": "{{credentials.organizationId}}",
      "webinarKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationId` | string | yes | Organization ID (zsoid) from Get Current User Details. Default: `{{credentials.organizationId}}`. |
| `webinarKey` | string | yes | Webinar key returned by List Webinars or Create Webinar. |
| `topic` | string | no | Webinar topic. |
| `startTime` | string | no | Webinar start time in Zoho's expected format. |
| `duration` | number | no | Webinar duration. |
| `timezone` | string | no | Webinar timezone. |
| `agenda` | string | no | Webinar agenda or description. |
| `presenter` | string | no | Presenter user ID. |
| `participants[]` | array<object> | no | Optional array of participant objects. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "session": {
        "accessCode": "string",
        "creator": "string",
        "creatorZuid": "string",
        "departmentId": "string",
        "departmentName": "Ava Chen",
        "dialinUrl": "https://example.com",
        "duration": "string",
        "encryptPassword": "string",
        "endTime": "string",
        "endTimeMillisec": 1,
        "isRecurring": true,
        "joinLink": "https://example.com",
        "meeting": {
          "zsoid": "string"
        },
        "meetingKey": "string",
        "offset": "string",
        "presenter": "string",
        "presenterEmail": "ava@example.com",
        "recurringType": "string",
        "registrationLink": "https://example.com",
        "source": "string",
        "startLink": "https://example.com",
        "startTime": "string",
        "startTimeMillisec": 1,
        "sys_id": 1,
        "timezone": "string",
        "topic": "string",
        "type": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `session.accessCode` | string |  |
| `session.creator` | string |  |
| `session.creatorZuid` | string |  |
| `session.departmentId` | string |  |
| `session.departmentName` | string |  |
| `session.dialinUrl` | string |  |
| `session.duration` | string |  |
| `session.encryptPassword` | string |  |
| `session.endTime` | string |  |
| `session.endTimeMillisec` | number |  |
| `session.isRecurring` | boolean |  |
| `session.joinLink` | string |  |
| `session.meeting.zsoid` | string |  |
| `session.meetingKey` | string |  |
| `session.offset` | string |  |
| `session.presenter` | string |  |
| `session.presenterEmail` | string |  |
| `session.recurringType` | string |  |
| `session.registrationLink` | string |  |
| `session.source` | string |  |
| `session.startLink` | string |  |
| `session.startTime` | string |  |
| `session.startTimeMillisec` | number |  |
| `session.sys_id` | number |  |
| `session.timezone` | string |  |
| `session.topic` | string |  |
| `session.type` | string |  |

## Native endpoint

Through the native Zoho Meeting API, this operation is `PUT /api/v2/:organizationId/webinar/:webinarKey.json` (base URL `https://meeting.zoho.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-webinar.md) for the provider-specific parameters and requirements.

