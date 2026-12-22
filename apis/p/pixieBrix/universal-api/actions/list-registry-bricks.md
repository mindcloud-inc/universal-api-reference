# PixieBrix: List Registry Bricks

Retrieves brick packages from the PixieBrix registry.

```
POST https://connect.mindcloud.co/v2/universal/apps/pixieBrix/actions/list-registry-bricks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PixieBrix `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pixieBrix/actions/list-registry-bricks/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pixieBrix/actions/list-registry-bricks/run', {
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

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `kind` | string | no | Registry brick kind filter. |
| `kindIn` | string | no | Comma-separated registry brick kinds to include. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "apiVersion": "string",
      "definitions": {},
      "extensionPoints": [
        {}
      ],
      "inputSchema": {},
      "kind": "string",
      "metadata": {},
      "options": {},
      "pipeline": [
        {}
      ],
      "sharing": {},
      "updated_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apiVersion` | string |  |
| `definitions` | object |  |
| `extensionPoints` | array<object> |  |
| `inputSchema` | object |  |
| `kind` | string |  |
| `metadata` | object |  |
| `options` | object |  |
| `pipeline` | array<object> |  |
| `sharing` | object |  |
| `updated_at` | date |  |

## Native endpoint

Through the native PixieBrix API, this operation is `GET /api/registry/bricks/` (base URL `https://app.pixiebrix.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-registry-bricks.md) for the provider-specific parameters and requirements.

