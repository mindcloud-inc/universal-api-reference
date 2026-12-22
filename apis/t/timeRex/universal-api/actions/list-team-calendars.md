# TimeRex: List Team Calendars

Retrieves calendars in a team from TimeRex.

```
POST https://connect.mindcloud.co/v2/universal/apps/timeRex/actions/list-team-calendars/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TimeRex `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timeRex/actions/list-team-calendars/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "teamId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timeRex/actions/list-team-calendars/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "teamId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `teamId` | string | yes | The TimeRex team identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "duration": 1,
      "folderName": {},
      "id": "string",
      "members": [
        {
          "groupNumber": {},
          "id": "string",
          "isSelf": true,
          "name": "Ava Chen"
        }
      ],
      "name": "Ava Chen",
      "onlineMeetingProvider": "string",
      "postTravelTime": 1,
      "preTravelTime": 1,
      "privateName": {},
      "teamId": "string",
      "type": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `duration` | number |  |
| `folderName` | object |  |
| `id` | string |  |
| `members[].groupNumber` | object |  |
| `members[].id` | string |  |
| `members[].isSelf` | boolean |  |
| `members[].name` | string |  |
| `name` | string |  |
| `onlineMeetingProvider` | string |  |
| `postTravelTime` | number |  |
| `preTravelTime` | number |  |
| `privateName` | object |  |
| `teamId` | string |  |
| `type` | string |  |
| `url` | string |  |

## Native endpoint

Through the native TimeRex API, this operation is `GET /teams/:teamId/calendars` (base URL `https://timerex.net/api/beta`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-team-calendars.md) for the provider-specific parameters and requirements.

