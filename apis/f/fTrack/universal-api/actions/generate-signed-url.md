# FTrack: Generate Signed URL

Generates a signed URL in FTrack.

```
POST https://connect.mindcloud.co/v2/universal/apps/fTrack/actions/generate-signed-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FTrack `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fTrack/actions/generate-signed-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "entityType": "Component",
    "entityKey": "3f6d5b1e-8b49-4e8d-9ad3-d1f7a1234567"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fTrack/actions/generate-signed-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "entityType": "Component",
      "entityKey": "3f6d5b1e-8b49-4e8d-9ad3-d1f7a1234567"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `entityType` | string | yes | Entity type for the component or entity. Example: `Component`. |
| `entityKey` | string | yes | Key or id identifying the entity. Example: `3f6d5b1e-8b49-4e8d-9ad3-d1f7a1234567`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native FTrack API returns.

## Native endpoint

Through the native FTrack API, this operation is `POST /api` (base URL `{{credentials.serverUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-signed-url.md) for the provider-specific parameters and requirements.

