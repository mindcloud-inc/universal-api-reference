# Neon: Add a OAuth provider

Adds an OAuth provider in Neon.

```
POST https://connect.mindcloud.co/v2/universal/apps/neon/actions/add-branch-neon-auth-oauth-provider/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Neon `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/neon/actions/add-branch-neon-auth-oauth-provider/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "project_id": "string",
    "branch_id": "string",
    "id": "0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/neon/actions/add-branch-neon-auth-oauth-provider/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "project_id": "string",
      "branch_id": "string",
      "id": "0"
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
| `branch_id` | string | yes | Neon API parameter branch_id |
| `id` | list | yes | Neon API parameter id One of: `0`, `1`, `2`, `3`. |
| `client_id` | string | no | Neon API parameter client_id |
| `client_secret` | string | no | Neon API parameter client_secret |
| `microsoft_tenant_id` | string | no | Neon API parameter microsoft_tenant_id |

## Response

```json
{
  "success": true,
  "data": [
    {
      "client_id": "string",
      "client_secret": "string",
      "id": [
        "string"
      ],
      "type": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `client_id` | string |  |
| `client_secret` | string |  |
| `id` | array |  |
| `type` | array |  |

## Native endpoint

Through the native Neon API, this operation is `POST /projects/:project_id/branches/:branch_id/auth/oauth_providers` (base URL `https://console.neon.tech/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-branch-neon-auth-oauth-provider.md) for the provider-specific parameters and requirements.

