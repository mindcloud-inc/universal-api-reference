# FireHydrant: Get Service

Retrieves a service from FireHydrant.

```
POST https://connect.mindcloud.co/v2/universal/apps/fireHydrant/actions/get-service/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FireHydrant `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fireHydrant/actions/get-service/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "serviceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fireHydrant/actions/get-service/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "serviceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `serviceId` | string | yes | The FireHydrant service ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activeIncidents": [
        "string"
      ],
      "alertOnAdd": true,
      "autoAddRespondingTeam": true,
      "checklists": [
        {}
      ],
      "completedChecks": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "environments": [
        {}
      ],
      "externalResources": [
        {}
      ],
      "functionalities": [
        {}
      ],
      "id": "string",
      "labels": {},
      "lastImport": {},
      "links": [
        {}
      ],
      "managedBy": {},
      "managedBySettings": {},
      "name": "Ava Chen",
      "owner": {},
      "serviceChecklistUpdatedAt": "2026-05-07T12:00:00.000Z",
      "serviceTier": 1,
      "slug": "string",
      "teams": [
        {}
      ],
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "updatedBy": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activeIncidents` | array<string> |  |
| `alertOnAdd` | boolean |  |
| `autoAddRespondingTeam` | boolean |  |
| `checklists` | array<object> |  |
| `completedChecks` | number |  |
| `createdAt` | date |  |
| `description` | string |  |
| `environments` | array<object> |  |
| `externalResources` | array<object> |  |
| `functionalities` | array<object> |  |
| `id` | string |  |
| `labels` | object |  |
| `lastImport` | object |  |
| `links` | array<object> |  |
| `managedBy` | object |  |
| `managedBySettings` | object |  |
| `name` | string |  |
| `owner` | object |  |
| `serviceChecklistUpdatedAt` | date |  |
| `serviceTier` | number |  |
| `slug` | string |  |
| `teams` | array<object> |  |
| `updatedAt` | date |  |
| `updatedBy` | object |  |

## Native endpoint

Through the native FireHydrant API, this operation is `GET /services/:service_id` (base URL `https://api.firehydrant.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-service.md) for the provider-specific parameters and requirements.

