# YepCode: Get execution

Retrieves details for an execution from YepCode.

```
POST https://connect.mindcloud.co/v2/universal/apps/yepCode/actions/get-execution/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a YepCode `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yepCode/actions/get-execution/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/yepCode/actions/get-execution/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Unique identifier of the execution to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "comment": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "createdBy": "string",
      "id": "string",
      "processId": "string",
      "returnValue": "string",
      "scheduledId": "string",
      "settings": {
        "agentPoolSlug": "string",
        "timeout": 1
      },
      "status": "string",
      "timeline": {
        "explanation": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `comment` | string | Optional execution comment |
| `createdAt` | date | Timestamp when the execution was started |
| `createdBy` | string | Username of the user who initiated the execution |
| `id` | string | Unique identifier (UUID) of the execution |
| `processId` | string | Unique identifier (UUID) of the process that was executed |
| `returnValue` | string | Return value from the process execution when available |
| `scheduledId` | string | Unique identifier (UUID) of the scheduled process that triggered the execution, when applicable |
| `settings.agentPoolSlug` | string | Agent pool where the execution ran |
| `settings.timeout` | number | Execution timeout in milliseconds |
| `status` | string | Current execution status |
| `timeline.explanation` | string | Explanation associated with the execution timeline |

## Native endpoint

Through the native YepCode API, this operation is `GET /executions/:id` (base URL `https://cloud.yepcode.io/api/{{credentials.team}}/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-execution.md) for the provider-specific parameters and requirements.

