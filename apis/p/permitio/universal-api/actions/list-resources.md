# Permit.io: List Resources



```
POST https://connect.mindcloud.co/v2/universal/apps/permitio/actions/list-resources/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Permit.io `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/permitio/actions/list-resources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projId": "string",
    "envId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/permitio/actions/list-resources/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projId": "string",
      "envId": "string"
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
| `projId` | string | yes | Permit project identifier or key. |
| `envId` | string | yes | Permit environment identifier or key. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actionGroups": {},
      "actions": {},
      "attributes": {},
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "environmentId": "string",
      "id": "string",
      "key": "string",
      "name": "Ava Chen",
      "organizationId": "string",
      "projectId": "string",
      "relations": {},
      "roles": {},
      "typeAttributes": {},
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "urn": "string",
      "v1compatName": "Ava Chen",
      "v1compatPath": "string",
      "v1compatType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actionGroups` | object |  |
| `actions` | object |  |
| `attributes` | object |  |
| `createdAt` | date |  |
| `description` | string |  |
| `environmentId` | string |  |
| `id` | string |  |
| `key` | string |  |
| `name` | string |  |
| `organizationId` | string |  |
| `projectId` | string |  |
| `relations` | object |  |
| `roles` | object |  |
| `typeAttributes` | object |  |
| `updatedAt` | date |  |
| `urn` | string |  |
| `v1compatName` | string |  |
| `v1compatPath` | string |  |
| `v1compatType` | string |  |

## Native endpoint

Through the native Permit.io API, this operation is `GET /v2/schema/:projId/:envId/resources` (base URL `https://api.permit.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-resources.md) for the provider-specific parameters and requirements.

