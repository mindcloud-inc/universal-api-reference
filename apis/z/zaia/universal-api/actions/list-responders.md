# Zaia: List Responders

Retrieves responder identities from your Zaia workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/zaia/actions/list-responders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zaia `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zaia/actions/list-responders/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zaia/actions/list-responders/run', {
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
      "entity": "string",
      "id": "string",
      "name": "Ava Chen",
      "picture": "string",
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `entity` | string | Responder entity type. |
| `id` | string | Responder UUID. |
| `name` | string | Responder display name. |
| `picture` | string | Responder picture URL when available. |
| `workspaceId` | string | Workspace UUID associated with the responder. |

## Native endpoint

Through the native Zaia API, this operation is `GET /api/v1/super-identities/responders` (base URL `https://api.endless.zaia.app`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-responders.md) for the provider-specific parameters and requirements.

