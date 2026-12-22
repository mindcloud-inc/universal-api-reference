# Daytona: Update Sandbox Public Status

Updates the sandbox public status in Daytona.

```
POST https://connect.mindcloud.co/v2/universal/apps/daytona/actions/update-sandbox-public-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Daytona `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/daytona/actions/update-sandbox-public-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sandboxIdOrName": "Ava Chen",
    "isPublic": true
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/daytona/actions/update-sandbox-public-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sandboxIdOrName": "Ava Chen",
      "isPublic": true
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sandboxIdOrName` | string | yes | Sandbox ID or name. |
| `isPublic` | boolean | yes | Whether the sandbox HTTP preview is publicly accessible. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "autoStopInterval": 1,
      "cpu": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "desiredState": "string",
      "disk": 1,
      "env": {},
      "gpu": 1,
      "id": "string",
      "labels": {},
      "memory": 1,
      "name": "Ava Chen",
      "networkBlockAll": true,
      "organizationId": "string",
      "public": true,
      "runnerId": "string",
      "snapshot": "string",
      "state": "string",
      "target": "string",
      "toolboxProxyUrl": "https://example.com",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "user": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `autoStopInterval` | number |  |
| `cpu` | number |  |
| `createdAt` | date |  |
| `desiredState` | string |  |
| `disk` | number |  |
| `env` | object |  |
| `gpu` | number |  |
| `id` | string |  |
| `labels` | object |  |
| `memory` | number |  |
| `name` | string |  |
| `networkBlockAll` | boolean |  |
| `organizationId` | string |  |
| `public` | boolean |  |
| `runnerId` | string |  |
| `snapshot` | string |  |
| `state` | string |  |
| `target` | string |  |
| `toolboxProxyUrl` | string |  |
| `updatedAt` | date |  |
| `user` | string |  |

## Native endpoint

Through the native Daytona API, this operation is `POST /sandbox/[:sandboxIdOrName]/public/[:isPublic]` (base URL `https://app.daytona.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-sandbox-public-status.md) for the provider-specific parameters and requirements.

