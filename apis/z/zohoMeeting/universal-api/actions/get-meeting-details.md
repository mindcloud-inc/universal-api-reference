# Zoho Meeting: Get Meeting Details

Retrieves meeting details from Zoho Meeting.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoMeeting/actions/get-meeting-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Meeting `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoMeeting/actions/get-meeting-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": "{{credentials.organizationId}}",
    "meetingKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoMeeting/actions/get-meeting-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationId": "{{credentials.organizationId}}",
      "meetingKey": "string"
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
| `meetingKey` | string | yes | Meeting key returned by List Meetings or Create Meeting. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "agenda": "string",
      "audioConference": {
        "type": 1
      },
      "departmentId": "string",
      "departmentName": "Ava Chen",
      "duration": "string",
      "durationInHours": "string",
      "encryptPwd": "string",
      "endTime": "string",
      "eTime": "string",
      "eventId": "string",
      "isCreatorUser": true,
      "isDepartmentAdmin": true,
      "isE2E": true,
      "isJoinBeforeHostAllowed": true,
      "isOtherOrg": true,
      "isPastSession": true,
      "isStaticMeeting": true,
      "isVideoMeeting": true,
      "joinLink": "https://example.com",
      "meetingEmbedUrl": "https://example.com",
      "meetingKey": "string",
      "presenter": "string",
      "presenterEmail": "ava@example.com",
      "presenterName": "Ava Chen",
      "pwd": "string",
      "reminderDetails": [
        {
          "reminderDateTime": "string",
          "reminderTime": 1,
          "timeFormat": "string"
        }
      ],
      "sDate": "string",
      "shortenJoinUrl": "https://example.com",
      "startLink": "https://example.com",
      "startTime": "string",
      "startTimeMillisec": 1,
      "status": 1,
      "sTime": "string",
      "timeFormat": "string",
      "timePeriod": "string",
      "timezone": "string",
      "timeZoneOriginal": "string",
      "topic": "string",
      "transcriptionLanguageCode": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `agenda` | string |  |
| `audioConference.type` | number |  |
| `departmentId` | string |  |
| `departmentName` | string |  |
| `duration` | string |  |
| `durationInHours` | string |  |
| `encryptPwd` | string |  |
| `endTime` | string |  |
| `eTime` | string |  |
| `eventId` | string |  |
| `isCreatorUser` | boolean |  |
| `isDepartmentAdmin` | boolean |  |
| `isE2E` | boolean |  |
| `isJoinBeforeHostAllowed` | boolean |  |
| `isOtherOrg` | boolean |  |
| `isPastSession` | boolean |  |
| `isStaticMeeting` | boolean |  |
| `isVideoMeeting` | boolean |  |
| `joinLink` | string |  |
| `meetingEmbedUrl` | string |  |
| `meetingKey` | string |  |
| `presenter` | string |  |
| `presenterEmail` | string |  |
| `presenterName` | string |  |
| `pwd` | string |  |
| `reminderDetails[].reminderDateTime` | string |  |
| `reminderDetails[].reminderTime` | number |  |
| `reminderDetails[].timeFormat` | string |  |
| `sDate` | string |  |
| `shortenJoinUrl` | string |  |
| `startLink` | string |  |
| `startTime` | string |  |
| `startTimeMillisec` | number |  |
| `status` | number |  |
| `sTime` | string |  |
| `timeFormat` | string |  |
| `timePeriod` | string |  |
| `timezone` | string |  |
| `timeZoneOriginal` | string |  |
| `topic` | string |  |
| `transcriptionLanguageCode` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Zoho Meeting API, this operation is `GET /api/v2/:organizationId/sessions/:meetingKey.json` (base URL `https://meeting.zoho.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-meeting-details.md) for the provider-specific parameters and requirements.

