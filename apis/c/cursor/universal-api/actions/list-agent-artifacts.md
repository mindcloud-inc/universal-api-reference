# Cursor: List Agent Artifacts



```
POST https://connect.mindcloud.co/v2/universal/apps/cursor/actions/list-agent-artifacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cursor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cursor/actions/list-agent-artifacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "bc_abc123"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cursor/actions/list-agent-artifacts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "bc_abc123"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Unique identifier for the cloud agent whose artifacts should be listed. Example: `bc_abc123`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "absolutePath": "string",
      "sizeBytes": 1,
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `absolutePath` | string | Absolute artifact path in the cloud agent environment. |
| `sizeBytes` | number | Artifact file size in bytes. |
| `updatedAt` | date | Last modified timestamp for the artifact. |

## Native endpoint

Through the native Cursor API, this operation is `GET /v0/agents/{{id}}/artifacts` (base URL `https://api.cursor.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-agent-artifacts.md) for the provider-specific parameters and requirements.

