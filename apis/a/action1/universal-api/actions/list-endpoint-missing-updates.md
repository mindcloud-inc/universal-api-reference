# Action1: List Endpoint Missing Updates

Retrieves missing updates from Action1 for a specific endpoint.

```
POST https://connect.mindcloud.co/v2/universal/apps/action1/actions/list-endpoint-missing-updates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Action1 `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/action1/actions/list-endpoint-missing-updates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orgId": "string",
    "endpointId": "endpoint-123"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/action1/actions/list-endpoint-missing-updates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orgId": "string",
      "endpointId": "endpoint-123"
    },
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
| `orgId` | string | yes | Action1 organization ID. |
| `endpointId` | string | yes | Managed endpoint ID. Example: `endpoint-123`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "builtin": "string",
      "description": "string",
      "id": "string",
      "internal_notes": "string",
      "kb_number": "string",
      "name": "Ava Chen",
      "optional": "string",
      "reboot_needed": "string",
      "recommended": "string",
      "scope": "string",
      "self": "string",
      "size": "string",
      "status": "string",
      "type": "string",
      "update_type": "string",
      "vendor": "string",
      "versions": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `builtin` | string |  |
| `description` | string |  |
| `id` | string |  |
| `internal_notes` | string |  |
| `kb_number` | string |  |
| `name` | string |  |
| `optional` | string |  |
| `reboot_needed` | string |  |
| `recommended` | string |  |
| `scope` | string |  |
| `self` | string |  |
| `size` | string |  |
| `status` | string |  |
| `type` | string |  |
| `update_type` | string |  |
| `vendor` | string |  |
| `versions` | string |  |

## Native endpoint

Through the native Action1 API, this operation is `GET /endpoints/managed/:orgId/:endpointId/missing-updates` (base URL `https://app.action1.com/api/3.0`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-endpoint-missing-updates.md) for the provider-specific parameters and requirements.

