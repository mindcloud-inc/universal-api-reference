# Gladia: Get Live Job

Retrieves a live job's status, parameters, and result from Gladia.

```
POST https://connect.mindcloud.co/v2/universal/apps/gladia/actions/get-live-job/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gladia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gladia/actions/get-live-job/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gladia/actions/get-live-job/run', {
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
| `id` | string | yes | Gladia live job identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "completedAt": "2026-05-07T12:00:00.000Z",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "customMetadata": {},
      "errorCode": 1,
      "file": {},
      "id": "string",
      "kind": "string",
      "messages": [
        {}
      ],
      "postSessionMetadata": {},
      "requestId": "string",
      "requestParams": {},
      "result": {},
      "status": "string",
      "version": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `completedAt` | date |  |
| `createdAt` | date |  |
| `customMetadata` | object |  |
| `errorCode` | number |  |
| `file` | object |  |
| `id` | string |  |
| `kind` | string |  |
| `messages` | array<object> |  |
| `postSessionMetadata` | object |  |
| `requestId` | string |  |
| `requestParams` | object |  |
| `result` | object |  |
| `status` | string |  |
| `version` | number |  |

## Native endpoint

Through the native Gladia API, this operation is `GET /v2/live/:id` (base URL `https://api.gladia.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-live-job.md) for the provider-specific parameters and requirements.

