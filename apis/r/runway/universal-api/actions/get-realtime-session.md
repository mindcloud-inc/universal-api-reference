# Runway: Get Realtime Session

Retrieves a realtime session from Runway.

```
POST https://connect.mindcloud.co/v2/universal/apps/runway/actions/get-realtime-session/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Runway `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/runway/actions/get-realtime-session/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/runway/actions/get-realtime-session/run', {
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
| `id` | string | yes | UUID of the realtime session to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clientSecret": "string",
      "createdAt": "string",
      "error": "string",
      "id": "string",
      "status": "string",
      "updatedAt": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clientSecret` | string |  |
| `createdAt` | string |  |
| `error` | string |  |
| `id` | string |  |
| `status` | string |  |
| `updatedAt` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Runway API, this operation is `GET /v1/realtime_sessions/[:id]` (base URL `https://api.dev.runwayml.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-realtime-session.md) for the provider-specific parameters and requirements.

