# Unkey: Get role

Retrieves a role record from Unkey.

```
POST https://connect.mindcloud.co/v2/universal/apps/unkey/actions/get-role/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Unkey `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/unkey/actions/get-role/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "role": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/unkey/actions/get-role/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "role": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `role` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "description": "string",
        "id": "string",
        "name": "Ava Chen",
        "permissions": [
          [
            {}
          ]
        ]
      },
      "meta": {
        "requestId": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object |  |
| `data.description` | string |  |
| `data.id` | string |  |
| `data.name` | string |  |
| `data.permissions[]` | array<object> |  |
| `data.permissions[].description` | string |  |
| `data.permissions[].id` | string |  |
| `data.permissions[].name` | string |  |
| `data.permissions[].slug` | string |  |
| `meta` | object |  |
| `meta.requestId` | string |  |

## Native endpoint

Through the native Unkey API, this operation is `POST /v2/permissions.getRole` (base URL `https://api.unkey.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-role.md) for the provider-specific parameters and requirements.

