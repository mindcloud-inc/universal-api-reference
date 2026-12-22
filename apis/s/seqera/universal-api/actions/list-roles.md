# Seqera: List Roles

Retrieves available roles from Seqera.

```
POST https://connect.mindcloud.co/v2/universal/apps/seqera/actions/list-roles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Seqera `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seqera/actions/list-roles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orgId": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seqera/actions/list-roles/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orgId": 1
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orgId` | number | yes |  |
| `limit` | number | no | Maximum number of roles to return. |
| `offset` | number | no | Number of roles to skip before returning results. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "roles": [
        {
          "description": "string",
          "isPredefined": true,
          "name": "Ava Chen"
        }
      ],
      "totalSize": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `roles` | array<object> | Available roles. |
| `roles[].description` | string | Role description. |
| `roles[].isPredefined` | boolean | Whether the role is predefined. |
| `roles[].name` | string | Role name. |
| `totalSize` | number | Total number of roles returned. |

## Native endpoint

Through the native Seqera API, this operation is `GET /roles` (base URL `https://api.cloud.seqera.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-roles.md) for the provider-specific parameters and requirements.

