# Cursor: Get Agent Artifact Download URL



```
POST https://connect.mindcloud.co/v2/universal/apps/cursor/actions/get-agent-artifact-download-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cursor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cursor/actions/get-agent-artifact-download-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "bc_abc123",
    "path": "/opt/cursor/artifacts/screenshot.png"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cursor/actions/get-agent-artifact-download-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "bc_abc123",
      "path": "/opt/cursor/artifacts/screenshot.png"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Unique identifier for the cloud agent that produced the artifact. Example: `bc_abc123`. |
| `path` | string | yes | Absolute artifact path returned by List Agent Artifacts, for example `/opt/cursor/artifacts/screenshot.png`. Example: `/opt/cursor/artifacts/screenshot.png`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "expiresAt": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `expiresAt` | date | Expiration time for the presigned download URL. |
| `url` | string | Temporary presigned S3 download URL. |

## Native endpoint

Through the native Cursor API, this operation is `GET /v0/agents/{{id}}/artifacts/download` (base URL `https://api.cursor.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-agent-artifact-download-url.md) for the provider-specific parameters and requirements.

