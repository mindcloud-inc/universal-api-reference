# Deepset: Read Current User

Retrieves the current user from Deepset.

```
POST https://connect.mindcloud.co/v2/universal/apps/deepset/actions/read-current-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deepset `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deepset/actions/read-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deepset/actions/read-current-user/run', {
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
      "deleted": true,
      "email": "ava@example.com",
      "family_name": "Ava Chen",
      "given_name": "Ava Chen",
      "oauth_id": "string",
      "oauth_provider": "string",
      "organization": {
        "gpu_enabled": true,
        "local_builder_enabled": true,
        "max_workspaces": 1,
        "name": "Ava Chen",
        "organization_id": "string",
        "organization_type": "string",
        "role": "string",
        "workspaces": [
          {
            "name": "Ava Chen",
            "role": "string",
            "role_id": "string"
          }
        ]
      },
      "user_id": "string",
      "userflow_signature": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deleted` | boolean |  |
| `email` | string |  |
| `family_name` | string |  |
| `given_name` | string |  |
| `oauth_id` | string |  |
| `oauth_provider` | string |  |
| `organization.gpu_enabled` | boolean |  |
| `organization.local_builder_enabled` | boolean |  |
| `organization.max_workspaces` | number |  |
| `organization.name` | string |  |
| `organization.organization_id` | string |  |
| `organization.organization_type` | string |  |
| `organization.role` | string |  |
| `organization.workspaces[].name` | string |  |
| `organization.workspaces[].role` | string |  |
| `organization.workspaces[].role_id` | string |  |
| `user_id` | string |  |
| `userflow_signature` | string |  |

## Native endpoint

Through the native Deepset API, this operation is `GET /api/v1/me` (base URL `https://api.cloud.deepset.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/read-current-user.md) for the provider-specific parameters and requirements.

