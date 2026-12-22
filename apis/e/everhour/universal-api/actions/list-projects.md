# Everhour: List Projects

Retrieves projects from Everhour.

```
POST https://connect.mindcloud.co/v2/universal/apps/everhour/actions/list-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Everhour `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/everhour/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/everhour/actions/list-projects/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | string | no | Maximum number of records to return. |
| `query` | string | no | Filter projects by name or search term. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "billing": {},
      "budget": {},
      "canSyncTasks": true,
      "changeProtected": true,
      "client": 1,
      "connectionStatus": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "editable": true,
      "enableResourcePlanner": true,
      "estimatesType": "string",
      "favorite": true,
      "foreign": true,
      "hasWebhook": true,
      "id": "string",
      "isTemplate": true,
      "name": "Ava Chen",
      "platform": "string",
      "privacy": "string",
      "rate": {},
      "status": "string",
      "type": "string",
      "users": [
        1
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billing` | object |  |
| `budget` | object |  |
| `canSyncTasks` | boolean |  |
| `changeProtected` | boolean |  |
| `client` | number |  |
| `connectionStatus` | string |  |
| `createdAt` | date |  |
| `editable` | boolean |  |
| `enableResourcePlanner` | boolean |  |
| `estimatesType` | string |  |
| `favorite` | boolean |  |
| `foreign` | boolean |  |
| `hasWebhook` | boolean |  |
| `id` | string |  |
| `isTemplate` | boolean |  |
| `name` | string |  |
| `platform` | string |  |
| `privacy` | string |  |
| `rate` | object |  |
| `status` | string |  |
| `type` | string |  |
| `users` | array<number> |  |

## Native endpoint

Through the native Everhour API, this operation is `GET /projects` (base URL `https://api.everhour.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-projects.md) for the provider-specific parameters and requirements.

