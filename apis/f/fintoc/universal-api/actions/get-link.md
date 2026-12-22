# Fintoc: Get Link

Retrieves a link from Fintoc.

```
POST https://connect.mindcloud.co/v2/universal/apps/fintoc/actions/get-link/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fintoc `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fintoc/actions/get-link/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "link_token": "lin_..."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fintoc/actions/get-link/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "link_token": "lin_..."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `link_token` | string | yes | Fintoc link token (for example `lin_...`). Example: `lin_...`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accounts": [
        {}
      ],
      "active": true,
      "created_at": "string",
      "holder_id": "string",
      "holder_type": "string",
      "id": "string",
      "institution": {},
      "link_token": "https://example.com",
      "mode": "string",
      "object": "string",
      "status": "string",
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accounts` | array<object> |  |
| `active` | boolean |  |
| `created_at` | string |  |
| `holder_id` | string |  |
| `holder_type` | string |  |
| `id` | string |  |
| `institution` | object |  |
| `link_token` | string |  |
| `mode` | string |  |
| `object` | string |  |
| `status` | string |  |
| `username` | string |  |

## Native endpoint

Through the native Fintoc API, this operation is `GET /v1/links/:link_token` (base URL `https://api.fintoc.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-link.md) for the provider-specific parameters and requirements.

