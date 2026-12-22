# Neon: Add JWKS URL

Adds a JWKS URL to a project in Neon.

```
POST https://connect.mindcloud.co/v2/universal/apps/neon/actions/add-project-jwks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Neon `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/neon/actions/add-project-jwks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "project_id": "string",
    "jwks_url": "https://example.com",
    "provider_name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/neon/actions/add-project-jwks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "project_id": "string",
      "jwks_url": "https://example.com",
      "provider_name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes | Neon API parameter project_id |
| `jwks_url` | string | yes | Neon API parameter jwks_url |
| `provider_name` | string | yes | Neon API parameter provider_name |
| `branch_id` | string | no | Neon API parameter branch_id |
| `jwt_audience` | string | no | Neon API parameter jwt_audience |
| `role_names[]` | array<string> | no | Neon API parameter role_names |
| `skip_role_creation` | boolean | no | Neon API parameter skip_role_creation |

## Response

```json
{
  "success": true,
  "data": [
    {
      "jwks": {},
      "operations": [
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
| `jwks` | object |  |
| `operations` | array<object> |  |

## Native endpoint

Through the native Neon API, this operation is `POST /projects/:project_id/jwks` (base URL `https://console.neon.tech/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-project-jwks.md) for the provider-specific parameters and requirements.

