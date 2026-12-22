# actiTIME: Get Time Track

Retrieves time track records from actiTIME by date range.

```
POST https://connect.mindcloud.co/v2/universal/apps/actiTIME/actions/get-time-track/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a actiTIME `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/actiTIME/actions/get-time-track/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dateFrom": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/actiTIME/actions/get-time-track/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dateFrom": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `approved` | boolean | no | Filter approved vs not-approved time track. |
| `customerIds` | string | no | Comma-separated customer ids. |
| `dateFrom` | string | yes | Start date of requested time track in YYYY-MM-DD format. |
| `dateTo` | string | no | End date of requested time track in YYYY-MM-DD format. |
| `includeReferenced` | string | no | Comma-separated referenced objects to include. |
| `projectIds` | string | no | Comma-separated project ids. |
| `stopAfter` | number | no | Approximate number of time-track records to return. |
| `taskIds` | string | no | Comma-separated task ids. |
| `userIds` | string | no | Comma-separated user ids. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "date": "2026-05-07T12:00:00.000Z",
      "dayOffset": 1,
      "records": [
        {
          "taskId": 1,
          "time": 1
        }
      ],
      "userId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `date` | date | Time-track date. |
| `dayOffset` | number | Offset in days from the requested start date. |
| `records[].taskId` | number | Tracked task identifier for the day. |
| `records[].time` | number | Tracked time in minutes for the task. |
| `userId` | number | User identifier. |

## Native endpoint

Through the native actiTIME API, this operation is `GET /timetrack` (base URL `{{credentials.instanceUrl}}/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-time-track.md) for the provider-specific parameters and requirements.

