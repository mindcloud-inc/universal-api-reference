# Hyperbrowser: Get Session



```
POST https://connect.mindcloud.co/v2/universal/apps/hyperbrowser/actions/get-session/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hyperbrowser `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hyperbrowser/actions/get-session/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hyperbrowser/actions/get-session/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `id` | string | yes | Session identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "computerActionEndpoint": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "creditBreakdown": {},
      "id": "string",
      "launchState": {},
      "liveDomain": "string",
      "liveUrl": "https://example.com",
      "sessionUrl": "https://example.com",
      "status": "string",
      "teamId": "string",
      "token": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "webdriverEndpoint": "string",
      "wsEndpoint": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `computerActionEndpoint` | string |  |
| `createdAt` | date |  |
| `creditBreakdown` | object |  |
| `id` | string |  |
| `launchState` | object |  |
| `liveDomain` | string |  |
| `liveUrl` | string |  |
| `sessionUrl` | string |  |
| `status` | string |  |
| `teamId` | string |  |
| `token` | string |  |
| `updatedAt` | date |  |
| `webdriverEndpoint` | string |  |
| `wsEndpoint` | string |  |

## Native endpoint

Through the native Hyperbrowser API, this operation is `GET /api/session/:id` (base URL `https://api.hyperbrowser.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-session.md) for the provider-specific parameters and requirements.

