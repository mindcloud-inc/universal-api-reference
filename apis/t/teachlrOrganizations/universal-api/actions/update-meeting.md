# Teachlr Organizations: Update Meeting



```
POST https://connect.mindcloud.co/v2/universal/apps/teachlrOrganizations/actions/update-meeting/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Teachlr Organizations `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teachlrOrganizations/actions/update-meeting/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "meetingId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/teachlrOrganizations/actions/update-meeting/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "meetingId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `date` | string | no | Updated meeting date. |
| `meetingId` | string | yes | Identifier of the meeting to update. |
| `time` | string | no | Updated meeting time. |
| `timezone` | string | no | Updated meeting timezone. |
| `topic` | string | no | Updated topic of the meeting. |
| `duration` | number | no | Updated meeting duration. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "date": "string",
      "duration": 1,
      "hostEmail": "ava@example.com",
      "meetingId": 1,
      "time": "string",
      "timezone": "string",
      "topic": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `date` | string |  |
| `duration` | number |  |
| `hostEmail` | string |  |
| `meetingId` | number |  |
| `time` | string |  |
| `timezone` | string |  |
| `topic` | string |  |

## Native endpoint

Through the native Teachlr Organizations API, this operation is `PUT /meetings/:meetingId` (base URL `https://api.teachlr.com/mindcloudteachlr337933/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-meeting.md) for the provider-specific parameters and requirements.

