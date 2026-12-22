# Scoro: View Permission Set

Retrieves permission set details from Scoro.

```
POST https://connect.mindcloud.co/v2/universal/apps/scoro/actions/view-permission-set/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scoro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scoro/actions/view-permission-set/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scoro/actions/view-permission-set/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | no | Scoro permission set ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "role_id": 1,
      "role_name": "Ava Chen",
      "role_users": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `role_id` | number |  |
| `role_name` | string |  |
| `role_users` | array<object> |  |

## Native endpoint

Through the native Scoro API, this operation is `POST userRoles/view/:id` (base URL `{{credentials.subdomain}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/view-permission-set.md) for the provider-specific parameters and requirements.

