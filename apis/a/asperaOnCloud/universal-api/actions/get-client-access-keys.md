# Aspera on Cloud: List Client Access Keys

Retrieves client access keys from Aspera on Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/asperaOnCloud/actions/get-client-access-keys/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Aspera on Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/asperaOnCloud/actions/get-client-access-keys/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/asperaOnCloud/actions/get-client-access-keys/run', {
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
      "created_at": "string",
      "id": "string",
      "name": "Ava Chen",
      "node_id": "string",
      "permission_id": "string",
      "root_file_id": "string",
      "updated_at": "string",
      "workspace_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | string |  |
| `id` | string |  |
| `name` | string |  |
| `node_id` | string |  |
| `permission_id` | string |  |
| `root_file_id` | string |  |
| `updated_at` | string |  |
| `workspace_id` | string |  |

## Native endpoint

Through the native Aspera on Cloud API, this operation is `GET /v1/client_access_keys` (base URL `https://api.ibmaspera.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-client-access-keys.md) for the provider-specific parameters and requirements.

