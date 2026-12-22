# Zoho Meeting: Get Webinar Details

Retrieves webinar details from Zoho Meeting.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoMeeting/actions/get-webinar-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Meeting `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoMeeting/actions/get-webinar-details/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoMeeting/actions/get-webinar-details/run', {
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "session": {
        "agenda": "string",
        "attendeesCount": 1,
        "contactEmail": "ava@example.com",
        "creatorZuid": "string",
        "departmentId": "string",
        "departmentName": "Ava Chen",
        "digest": "string",
        "displayName": "Ava Chen",
        "duration": 1,
        "endTime": "string",
        "endtimeFormat": "string",
        "endTimeMillisec": 1,
        "instanceId": "string",
        "isDepartmentAdmin": true,
        "isPastSession": true,
        "isSessionStarted": true,
        "meetingKey": "string",
        "offset": "string",
        "presenter": "string",
        "presenterEmail": "ava@example.com",
        "regEmbedURL": "https://example.com",
        "registrationCount": 1,
        "registrationLink": "https://example.com",
        "registrationRequired": true,
        "service": 1,
        "startLink": "https://example.com",
        "startTime": "string",
        "startTimeMillisec": 1,
        "timeFormat": "string",
        "timezone": "string",
        "topic": "string",
        "webinarType": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `session.agenda` | string |  |
| `session.attendeesCount` | number |  |
| `session.contactEmail` | string |  |
| `session.creatorZuid` | string |  |
| `session.departmentId` | string |  |
| `session.departmentName` | string |  |
| `session.digest` | string |  |
| `session.displayName` | string |  |
| `session.duration` | number |  |
| `session.endTime` | string |  |
| `session.endtimeFormat` | string |  |
| `session.endTimeMillisec` | number |  |
| `session.instanceId` | string |  |
| `session.isDepartmentAdmin` | boolean |  |
| `session.isPastSession` | boolean |  |
| `session.isSessionStarted` | boolean |  |
| `session.meetingKey` | string |  |
| `session.offset` | string |  |
| `session.presenter` | string |  |
| `session.presenterEmail` | string |  |
| `session.regEmbedURL` | string |  |
| `session.registrationCount` | number |  |
| `session.registrationLink` | string |  |
| `session.registrationRequired` | boolean |  |
| `session.service` | number |  |
| `session.startLink` | string |  |
| `session.startTime` | string |  |
| `session.startTimeMillisec` | number |  |
| `session.timeFormat` | string |  |
| `session.timezone` | string |  |
| `session.topic` | string |  |
| `session.webinarType` | number |  |

## Native endpoint

Through the native Zoho Meeting API, this operation is `GET /api/v2/:organizationId/webinar/:webinarKey.json` (base URL `https://meeting.zoho.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-webinar-details.md) for the provider-specific parameters and requirements.

