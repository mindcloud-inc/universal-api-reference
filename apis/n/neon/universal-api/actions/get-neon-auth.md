# Neon: Get details of Neon Auth for the branch

Retrieves Neon Auth details for the branch from Neon.

```
POST https://connect.mindcloud.co/v2/universal/apps/neon/actions/get-neon-auth/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Neon `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/neon/actions/get-neon-auth/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "project_id": "string",
    "branch_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/neon/actions/get-neon-auth/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "project_id": "string",
      "branch_id": "string"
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "auth_provider": [
        "string"
      ],
      "auth_provider_project_id": "string",
      "base_url": "https://example.com",
      "branch_id": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "db_name": "Ava Chen",
      "jwks_url": "https://example.com",
      "name": "Ava Chen",
      "owned_by": [
        "string"
      ],
      "transfer_status": [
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
| `auth_provider` | array |  |
| `auth_provider_project_id` | string |  |
| `base_url` | string |  |
| `branch_id` | string |  |
| `created_at` | date |  |
| `db_name` | string |  |
| `jwks_url` | string |  |
| `name` | string |  |
| `owned_by` | array |  |
| `transfer_status` | array |  |

## Native endpoint

Through the native Neon API, this operation is `GET /projects/:project_id/branches/:branch_id/auth` (base URL `https://console.neon.tech/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-neon-auth.md) for the provider-specific parameters and requirements.

