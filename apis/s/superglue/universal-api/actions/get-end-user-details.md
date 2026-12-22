# Superglue: Get End User Details



```
POST https://connect.mindcloud.co/v2/universal/apps/superglue/actions/get-end-user-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Superglue `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/superglue/actions/get-end-user-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "endUserId": "550e8400-e29b-41d4-a716-446655440000"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/superglue/actions/get-end-user-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "endUserId": "550e8400-e29b-41d4-a716-446655440000"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `endUserId` | string | yes | Internal Superglue end-user ID. Example: `550e8400-e29b-41d4-a716-446655440000`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allowedSystems": [
        "string"
      ],
      "createdAt": "2026-05-07T12:00:00.000Z",
      "credentials": [
        {
          "hasCredentials": true,
          "systemId": "string",
          "systemName": "Ava Chen"
        }
      ],
      "email": "ava@example.com",
      "externalId": "string",
      "id": "string",
      "metadata": {},
      "name": "Ava Chen",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allowedSystems` | array<string> | System IDs this user can access. |
| `createdAt` | date | End user creation timestamp. |
| `credentials` | array<object> | Credential connection status entries for systems. |
| `credentials[].hasCredentials` | boolean | Whether credentials exist for the system. |
| `credentials[].systemId` | string | Credential system ID. |
| `credentials[].systemName` | string | Credential system name. |
| `email` | string | End user email address. |
| `externalId` | string | Application-defined external user ID. |
| `id` | string | Internal Superglue end user ID. |
| `metadata` | object | Custom metadata for the end user. |
| `name` | string | End user display name. |
| `updatedAt` | date | End user update timestamp. |

## Native endpoint

Through the native Superglue API, this operation is `GET /end-users/:endUserId` (base URL `https://api.superglue.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-end-user-details.md) for the provider-specific parameters and requirements.

