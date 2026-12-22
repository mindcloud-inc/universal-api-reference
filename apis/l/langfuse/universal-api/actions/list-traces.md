# Langfuse: List Traces

Retrieves traces from Langfuse.

```
POST https://connect.mindcloud.co/v2/universal/apps/langfuse/actions/list-traces/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Langfuse `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/langfuse/actions/list-traces/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/langfuse/actions/list-traces/run', {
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
| `environment` | string | no |  |
| `fields` | string | no |  |
| `filter` | string | no |  |
| `fromTimestamp` | string | no |  |
| `name` | string | no |  |
| `orderBy` | string | no |  |
| `release` | string | no |  |
| `sessionId` | string | no |  |
| `tags` | string | no |  |
| `toTimestamp` | string | no |  |
| `userId` | string | no |  |
| `version` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "environment": "string",
      "id": "string",
      "input": "string",
      "metadata": "string",
      "name": "Ava Chen",
      "output": "string",
      "public": true,
      "release": "string",
      "sessionId": "string",
      "tags": [
        "string"
      ],
      "timestamp": "2026-05-07T12:00:00.000Z",
      "userId": "string",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `environment` | string |  |
| `id` | string |  |
| `input` | string |  |
| `metadata` | string |  |
| `name` | string |  |
| `output` | string |  |
| `public` | boolean |  |
| `release` | string |  |
| `sessionId` | string |  |
| `tags` | array<string> |  |
| `timestamp` | date |  |
| `userId` | string |  |
| `version` | string |  |

## Native endpoint

Through the native Langfuse API, this operation is `GET /traces` (base URL `https://cloud.langfuse.com/api/public`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-traces.md) for the provider-specific parameters and requirements.

