# Hex: Get Project Run



```
POST https://connect.mindcloud.co/v2/universal/apps/hex/actions/get-project-run/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hex `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hex/actions/get-project-run/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string",
    "runId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hex/actions/get-project-run/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string",
      "runId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | Unique ID for a Hex project. |
| `runId` | string | yes | Unique ID for a Hex project run. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "elapsedTime": 1,
      "endTime": "2026-05-07T12:00:00.000Z",
      "flagConfigOverride": "string",
      "notifications": [
        {}
      ],
      "projectId": "string",
      "projectVersion": 1,
      "runId": "string",
      "runUrl": "https://example.com",
      "startTime": "2026-05-07T12:00:00.000Z",
      "stateEvents": [
        {}
      ],
      "status": "string",
      "traceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `elapsedTime` | number |  |
| `endTime` | date |  |
| `flagConfigOverride` | string |  |
| `notifications` | array<object> |  |
| `projectId` | string |  |
| `projectVersion` | number |  |
| `runId` | string |  |
| `runUrl` | string |  |
| `startTime` | date |  |
| `stateEvents` | array<object> |  |
| `status` | string |  |
| `traceId` | string |  |

## Native endpoint

Through the native Hex API, this operation is `GET /projects/:projectId/runs/:runId` (base URL `https://app.hex.tech/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project-run.md) for the provider-specific parameters and requirements.

