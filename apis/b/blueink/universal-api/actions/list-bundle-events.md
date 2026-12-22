# Blueink: List Bundle Events

Retrieves event history for a Blueink bundle.

```
POST https://connect.mindcloud.co/v2/universal/apps/blueink/actions/list-bundle-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Blueink `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blueink/actions/list-bundle-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bundleSlug": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blueink/actions/list-bundle-events/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bundleSlug": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bundleSlug` | string | yes | Bundle slug to inspect events for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "kind": "string",
      "packetId": "string",
      "timestamp": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `kind` | string |  |
| `packetId` | string |  |
| `timestamp` | date |  |

## Native endpoint

Through the native Blueink API, this operation is `GET /bundles/:bundleSlug/events/` (base URL `https://api.blueink.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-bundle-events.md) for the provider-specific parameters and requirements.

