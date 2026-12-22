# Hamsa: List Web Tools

Retrieves available web tools from Hamsa.

```
POST https://connect.mindcloud.co/v2/universal/apps/hamsa/actions/list-web-tools/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hamsa `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hamsa/actions/list-web-tools/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hamsa/actions/list-web-tools/run', {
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
| `collectionId` | string | no |  |
| `isActive` | string | no |  |
| `returnUncategorized` | string | no |  |
| `search` | string | no |  |
| `skip` | number | no | Default: `1`. |
| `take` | number | no | Default: `10`. |
| `type` | string | no |  |
| `voiceAgentId` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "async": true,
      "collectionId": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "id": "string",
      "isActive": true,
      "name": "Ava Chen",
      "persistentId": "string",
      "toolSettings": {
        "methodType": "string",
        "serverUrl": "https://example.com"
      },
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "version": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `async` | boolean |  |
| `collectionId` | string |  |
| `createdAt` | date |  |
| `description` | string |  |
| `id` | string |  |
| `isActive` | boolean |  |
| `name` | string |  |
| `persistentId` | string |  |
| `toolSettings.methodType` | string |  |
| `toolSettings.serverUrl` | string |  |
| `type` | string |  |
| `updatedAt` | date |  |
| `version` | number |  |

## Native endpoint

Through the native Hamsa API, this operation is `GET /v2/voice-agents/web-tool/list` (base URL `https://api.tryhamsa.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-web-tools.md) for the provider-specific parameters and requirements.

