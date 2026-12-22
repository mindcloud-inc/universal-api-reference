# Gladia: Update Live Job Debug Params

Updates live job debug parameters in Gladia.

```
POST https://connect.mindcloud.co/v2/universal/apps/gladia/actions/update-live-job-debug-params/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gladia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gladia/actions/update-live-job-debug-params/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gladia/actions/update-live-job-debug-params/run', {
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
| `id` | string | yes | Gladia live job identifier. |
| `postSessionMetadata` | object | no | Debug metadata object stored in the live job request params after the session ends. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "status": 1,
      "updated": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `status` | number |  |
| `updated` | boolean |  |

## Native endpoint

Through the native Gladia API, this operation is `PATCH /v2/live/:id` (base URL `https://api.gladia.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-live-job-debug-params.md) for the provider-specific parameters and requirements.

