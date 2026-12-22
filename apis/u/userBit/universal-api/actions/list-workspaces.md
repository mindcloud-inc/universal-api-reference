# UserBit: List Workspaces

Retrieves accessible workspaces from the UserBit account.

```
POST https://connect.mindcloud.co/v2/universal/apps/userBit/actions/list-workspaces/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UserBit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/userBit/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/userBit/actions/list-workspaces/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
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
      "id": "string",
      "label": "string",
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Workspace identifier. |
| `label` | string | Workspace display label. |
| `value` | string | Workspace value token returned by UserBit. |

## Native endpoint

Through the native UserBit API, this operation is `GET /v1/workspaces/list` (base URL `https://userbit.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-workspaces.md) for the provider-specific parameters and requirements.

