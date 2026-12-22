# Superglue: List Tools

Retrieves tools from Superglue.

```
POST https://connect.mindcloud.co/v2/universal/apps/superglue/actions/list-tools/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Superglue `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/superglue/actions/list-tools/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/superglue/actions/list-tools/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "inputSchema": {},
      "instruction": "string",
      "outputTransform": "string",
      "steps": [
        {}
      ],
      "systemIds": [
        "string"
      ],
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date | Tool creation timestamp. |
| `id` | string | Superglue tool identifier. |
| `inputSchema` | object | JSON schema for tool inputs. |
| `instruction` | string | Human-readable instruction describing what the tool does. |
| `outputTransform` | string | Optional output transformation expression. |
| `steps` | array<object> | Ordered execution steps that make up the tool. |
| `systemIds` | array<string> | System identifiers used by the tool. |
| `updatedAt` | date | Tool update timestamp. |

## Native endpoint

Through the native Superglue API, this operation is `GET /tools` (base URL `https://api.superglue.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-tools.md) for the provider-specific parameters and requirements.

