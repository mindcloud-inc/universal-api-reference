# QStash: Get Schedule

Retrieves a schedule from QStash by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/qStash/actions/get-schedule/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a QStash `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/qStash/actions/get-schedule/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "scheduleId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/qStash/actions/get-schedule/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "scheduleId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `scheduleId` | string | yes | Identifier of the schedule to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "body": "string",
      "callerIP": "string",
      "createdAt": 1,
      "cron": "string",
      "destination": "string",
      "header": {},
      "isPaused": true,
      "method": "string",
      "parallelism": 1,
      "retries": 1,
      "scheduleId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `body` | string |  |
| `callerIP` | string |  |
| `createdAt` | number |  |
| `cron` | string |  |
| `destination` | string |  |
| `header` | object |  |
| `isPaused` | boolean |  |
| `method` | string |  |
| `parallelism` | number |  |
| `retries` | number |  |
| `scheduleId` | string |  |

## Native endpoint

Through the native QStash API, this operation is `GET /v2/schedules/:scheduleId` (base URL `https://qstash-eu-central-1.upstash.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-schedule.md) for the provider-specific parameters and requirements.

