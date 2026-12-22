# Clockify: Create Project

Creates a new project in Clockify.

```
POST https://connect.mindcloud.co/v2/universal/apps/clockify/actions/create-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clockify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clockify/actions/create-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "string",
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clockify/actions/create-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": "string",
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
| `costRate.amount` | number | no |  |
| `costRate.since` | date | no |  |
| `estimate.estimate` | string | no |  |
| `estimate.type` | list<string> | no | One of: `AUTO`, `MANUAL`. |
| `hourlyRate.amount` | number | no |  |
| `hourlyRate.since` | date | no |  |
| `workspaceId` | list<string> | yes |  |
| `name` | string | yes |  |
| `billable` | boolean | no |  |
| `clientId` | string | no |  |
| `color` | string | no |  |
| `costRate` | object | no |  |
| `estimate` | object | no |  |
| `hourlyRate` | object | no |  |
| `isPublic` | boolean | no |  |
| `note` | string | no |  |
| `memberships[]` | array<object> | no |  |
| `tasks[]` | array<object> | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "billable": true,
      "clientId": "string",
      "clientName": "Ava Chen",
      "color": "string",
      "costRate": {},
      "duration": "string",
      "estimate": {},
      "hourlyRate": {},
      "id": "string",
      "memberships": [
        {}
      ],
      "name": "Ava Chen",
      "note": "string",
      "public": true,
      "template": true,
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean |  |
| `billable` | boolean |  |
| `clientId` | string |  |
| `clientName` | string |  |
| `color` | string |  |
| `costRate` | object |  |
| `duration` | string |  |
| `estimate` | object |  |
| `hourlyRate` | object |  |
| `id` | string |  |
| `memberships` | array<object> |  |
| `name` | string |  |
| `note` | string |  |
| `public` | boolean |  |
| `template` | boolean |  |
| `workspaceId` | string |  |

## Native endpoint

Through the native Clockify API, this operation is `POST workspaces/:workspaceId/projects` (base URL `https://api.clockify.me/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-project.md) for the provider-specific parameters and requirements.

