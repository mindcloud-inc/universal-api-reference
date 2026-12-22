# actiTIME: Get User Schedule

Retrieves a user's schedule from actiTIME.

```
POST https://connect.mindcloud.co/v2/universal/apps/actiTIME/actions/get-user-schedule/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a actiTIME `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/actiTIME/actions/get-user-schedule/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/actiTIME/actions/get-user-schedule/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dateFrom` | string | no | Start date of requested schedule in YYYY-MM-DD format. |
| `dateTo` | string | no | End date of requested schedule in YYYY-MM-DD format. |
| `uid` | string | yes | User ID or username. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dateFrom": "2026-05-07T12:00:00.000Z",
      "dateTo": "2026-05-07T12:00:00.000Z",
      "schedule": [
        1
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dateFrom` | date | Start date of the returned schedule. |
| `dateTo` | date | End date of the returned schedule. |
| `schedule[]` | number | Daily work duration in minutes. |

## Native endpoint

Through the native actiTIME API, this operation is `GET /users/:uid/schedule` (base URL `{{credentials.instanceUrl}}/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-schedule.md) for the provider-specific parameters and requirements.

