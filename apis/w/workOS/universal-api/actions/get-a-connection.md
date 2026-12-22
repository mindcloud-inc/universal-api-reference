# WorkOS: Get a Connection

Retrieves a connection from your WorkOS environment.

```
POST https://connect.mindcloud.co/v2/universal/apps/workOS/actions/get-a-connection/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WorkOS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/workOS/actions/get-a-connection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/workOS/actions/get-a-connection/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Unique identifier for the Connection. |
| `id` | string | yes | Unique identifier for the Connection. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "connection_type": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "domains": [
        {}
      ],
      "id": "string",
      "message": "string",
      "name": "Ava Chen",
      "object": "string",
      "options": {},
      "organization_id": "string",
      "state": "string",
      "status": "string",
      "updated_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `connection_type` | string | The type of the SSO Connection used to authenticate the user. The Connection type may be used to dynamically generate authorization URLs. |
| `created_at` | date | An ISO 8601 timestamp. |
| `domains` | array<object> | List of Organization Domains. |
| `id` | string | Unique identifier for the Connection. |
| `message` | string | WorkOS response field message. |
| `name` | string | A human-readable name for the Connection. This will most commonly be the organization's name. |
| `object` | string | Distinguishes the Connection object. |
| `options` | object | Configuration options for SAML connections. Only present for SAML connection types. |
| `organization_id` | string | Unique identifier for the Organization in which the Connection resides. |
| `state` | string | Indicates whether a Connection is able to authenticate users. |
| `status` | string | Deprecated. Use `state` instead. |
| `updated_at` | date | An ISO 8601 timestamp. |

## Native endpoint

Through the native WorkOS API, this operation is `GET /connections/{id}` (base URL `https://api.workos.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-a-connection.md) for the provider-specific parameters and requirements.

