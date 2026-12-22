# Layer4: List Wallets

Retrieves wallets from Layer4.

```
POST https://connect.mindcloud.co/v2/universal/apps/layer4/actions/list-wallets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Layer4 `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/layer4/actions/list-wallets/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/layer4/actions/list-wallets/run', {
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
| `status[]` | array<string> | no | Filter wallets by one or more statuses: ACTIVE, PENDING, or DECLINED. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "name": "Ava Chen",
      "status": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "user": {},
      "workspace": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date | When the wallet was created. |
| `id` | string | The unique wallet identifier. |
| `name` | string | The wallet name assigned by the workspace owner. |
| `status` | string | The current wallet connection status. |
| `updatedAt` | date | When the wallet was last updated. |
| `user` | object | Connected user details for the wallet. |
| `workspace` | object | Workspace details for the wallet. |

## Native endpoint

Through the native Layer4 API, this operation is `GET /api/v1/wallets` (base URL `https://www.layer4.app`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-wallets.md) for the provider-specific parameters and requirements.

