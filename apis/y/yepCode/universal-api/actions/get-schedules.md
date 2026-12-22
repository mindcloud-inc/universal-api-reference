# YepCode: Get scheduled processes

Retrieves a list of scheduled processes from YepCode.

```
POST https://connect.mindcloud.co/v2/universal/apps/yepCode/actions/get-schedules/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a YepCode `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yepCode/actions/get-schedules/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/yepCode/actions/get-schedules/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `processId` | string | no | Filter scheduled processes by process ID. |
| `keywords` | string | no | Filter scheduled processes by process name or schedule comment keywords. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "comment": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "createdBy": "string",
      "cron": "string",
      "dateTime": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "paused": true,
      "processId": "string",
      "settings": {
        "agentPoolSlugs": [
          "string"
        ],
        "allowConcurrentExecutions": true
      },
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "updatedBy": "string",
      "versionId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `comment` | string | Comment for the scheduled process |
| `createdAt` | date | Timestamp when the scheduled process was created |
| `createdBy` | string | Username of the user who created the scheduled process |
| `cron` | string | Cron expression for periodic schedules |
| `dateTime` | date | Execution date and time for one-time schedules |
| `id` | string | Unique identifier (UUID) of the scheduled process |
| `paused` | boolean | Whether the schedule is currently paused |
| `processId` | string | Unique identifier (UUID) of the process that is scheduled |
| `settings.agentPoolSlugs` | array<string> | Agent pools used for scheduled executions |
| `settings.allowConcurrentExecutions` | boolean | Whether concurrent executions are allowed |
| `type` | string | Type of scheduled process |
| `updatedAt` | date | Timestamp when the scheduled process was last updated |
| `updatedBy` | string | Username of the user who last updated the scheduled process |
| `versionId` | string | Version tag or alias of the process version to execute |

## Native endpoint

Through the native YepCode API, this operation is `GET /schedules` (base URL `https://cloud.yepcode.io/api/{{credentials.team}}/rest`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-schedules.md) for the provider-specific parameters and requirements.

