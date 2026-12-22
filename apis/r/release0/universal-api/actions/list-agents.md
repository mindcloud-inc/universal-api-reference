# Release0: List Agents

Retrieves agents in a Release0 workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/release0/actions/list-agents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Release0 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/release0/actions/list-agents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/release0/actions/list-agents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspaceId` | string | yes | The workspace ID to list agents from. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "description": "string",
      "domainId": "string",
      "icon": "string",
      "id": "string",
      "isPublished": true,
      "name": "Ava Chen",
      "publicId": "string",
      "publishedAt": "string",
      "tags": [
        "string"
      ],
      "updatedAt": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `description` | string |  |
| `domainId` | string |  |
| `icon` | string |  |
| `id` | string |  |
| `isPublished` | boolean |  |
| `name` | string |  |
| `publicId` | string |  |
| `publishedAt` | string |  |
| `tags` | array<string> |  |
| `updatedAt` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Release0 API, this operation is `GET /v1/agents` (base URL `https://release0.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-agents.md) for the provider-specific parameters and requirements.

