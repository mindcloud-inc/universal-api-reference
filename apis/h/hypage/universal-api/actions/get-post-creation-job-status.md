# Hy.page: Get Post Creation Job Status



```
POST https://connect.mindcloud.co/v2/universal/apps/hypage/actions/get-post-creation-job-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hy.page `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hypage/actions/get-post-creation-job-status/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hypage/actions/get-post-creation-job-status/run', {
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
| `id` | string | yes | Post creation job ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "completedAt": "2026-05-07T12:00:00.000Z",
      "error": "string",
      "jobId": "string",
      "progress": 1,
      "result": {},
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `completedAt` | date |  |
| `error` | string |  |
| `jobId` | string |  |
| `progress` | number |  |
| `result` | object |  |
| `status` | string |  |

## Native endpoint

Through the native Hy.page API, this operation is `GET /hyax-api/v1/posts/jobs/:id` (base URL `https://platform.hyax.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-post-creation-job-status.md) for the provider-specific parameters and requirements.

