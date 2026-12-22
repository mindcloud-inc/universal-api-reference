# Permit.io: Create Role



```
POST https://connect.mindcloud.co/v2/universal/apps/permitio/actions/create-role/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Permit.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/permitio/actions/create-role/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projId": "string",
    "envId": "string",
    "key": "string",
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/permitio/actions/create-role/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projId": "string",
      "envId": "string",
      "key": "string",
      "name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projId` | string | yes | Permit project identifier or key. |
| `envId` | string | yes | Permit environment identifier or key. |
| `key` | string | yes | Unique role key within the Permit environment. |
| `name` | string | yes | Role display name. |
| `description` | string | no | Role description. |
| `permissions[]` | array<string> | no | Permission keys granted to the role. |
| `attributes` | object | no | Custom role attributes object. |
| `extends[]` | array<string> | no | Parent roles extended by this role. |
| `grantedTo` | object | no | Granting rules object for the role. |
| `v1compatSettings` | object | no | Legacy v1 compatibility settings object. |
| `v1compatAttributes` | object | no | Legacy v1 compatibility attributes object. |
| `v1compatIsBuiltIn` | boolean | no | Marks the role as built in for legacy compatibility. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {},
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "environmentId": "string",
      "extends": [
        "string"
      ],
      "grantedTo": {},
      "id": "string",
      "key": "string",
      "name": "Ava Chen",
      "organizationId": "string",
      "permissions": [
        "string"
      ],
      "projectId": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "v1compatAttributes": {},
      "v1compatSettings": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes` | object |  |
| `createdAt` | date |  |
| `description` | string |  |
| `environmentId` | string |  |
| `extends` | array<string> |  |
| `grantedTo` | object |  |
| `id` | string |  |
| `key` | string |  |
| `name` | string |  |
| `organizationId` | string |  |
| `permissions` | array<string> |  |
| `projectId` | string |  |
| `updatedAt` | date |  |
| `v1compatAttributes` | object |  |
| `v1compatSettings` | object |  |

## Native endpoint

Through the native Permit.io API, this operation is `POST /v2/schema/:projId/:envId/roles` (base URL `https://api.permit.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-role.md) for the provider-specific parameters and requirements.

