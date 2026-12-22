# Neon: Retrieve connection URI

Retrieves a connection URI from Neon.

```
POST https://connect.mindcloud.co/v2/universal/apps/neon/actions/get-connection-uri/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Neon `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/neon/actions/get-connection-uri/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "project_id": "string",
    "database_name": "Ava Chen",
    "role_name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/neon/actions/get-connection-uri/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "project_id": "string",
      "database_name": "Ava Chen",
      "role_name": "Ava Chen"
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
| `database_name` | string | yes | Neon API parameter database_name |
| `role_name` | string | yes | Neon API parameter role_name |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `branch_id` | string | no | Neon API parameter branch_id |
| `endpoint_id` | string | no | Neon API parameter endpoint_id |
| `pooled` | boolean | no | Neon API parameter pooled |

## Response

```json
{
  "success": true,
  "data": [
    {
      "uri": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `uri` | string |  |

## Native endpoint

Through the native Neon API, this operation is `GET /projects/:project_id/connection_uri` (base URL `https://console.neon.tech/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-connection-uri.md) for the provider-specific parameters and requirements.

