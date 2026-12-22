# Convert: List API Keys

Retrieves API keys from Convert for an account.

```
POST https://connect.mindcloud.co/v2/universal/apps/convert/actions/list-api-keys/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Convert `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/convert/actions/list-api-keys/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/convert/actions/list-api-keys/run', {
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
      "auth_type": "string",
      "key_id": "string",
      "key_secret": "string",
      "name": "Ava Chen",
      "projects": [
        1
      ],
      "role": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `auth_type` | string | Authentication type for this API key. |
| `key_id` | string | Public identifier for the API key pair. |
| `key_secret` | string | Secret part of the API key pair; may be masked after creation. |
| `name` | string | Friendly name for the API key. |
| `projects` | array<number> | Project IDs this API key is authorized to access. |
| `role` | string | Role assigned to this API key. |

## Native endpoint

Through the native Convert API, this operation is `GET /accounts/:account_id/api-keys` (base URL `https://api.convert.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-api-keys.md) for the provider-specific parameters and requirements.

