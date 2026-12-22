# Neon: Revoke project access

Revokes a project access from Neon.

```
POST https://connect.mindcloud.co/v2/universal/apps/neon/actions/revoke-permission-from-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Neon `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/neon/actions/revoke-permission-from-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "project_id": "string",
    "permission_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/neon/actions/revoke-permission-from-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "project_id": "string",
      "permission_id": "string"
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
| `permission_id` | string | yes | Neon API parameter permission_id |

## Response

```json
{
  "success": true,
  "data": [
    {
      "granted_at": "2026-05-07T12:00:00.000Z",
      "granted_to_email": "ava@example.com",
      "id": "string",
      "revoked_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `granted_at` | date |  |
| `granted_to_email` | string |  |
| `id` | string |  |
| `revoked_at` | date |  |

## Native endpoint

Through the native Neon API, this operation is `DELETE /projects/:project_id/permissions/:permission_id` (base URL `https://console.neon.tech/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/revoke-permission-from-project.md) for the provider-specific parameters and requirements.

