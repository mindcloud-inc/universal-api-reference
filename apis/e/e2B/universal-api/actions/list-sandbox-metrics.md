# E2B: List Sandbox Metrics

Retrieves metrics for sandboxes from E2B.

```
POST https://connect.mindcloud.co/v2/universal/apps/e2B/actions/list-sandbox-metrics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a E2B `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/e2B/actions/list-sandbox-metrics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sandboxIds": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/e2B/actions/list-sandbox-metrics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sandboxIds": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sandboxIds` | string<string> | yes | Comma-separated list of sandbox IDs to get metrics for. Accepts multiple values in one string, delimited by `,`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "sandboxes": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `sandboxes` | object | Metrics keyed by sandbox ID. |

## Native endpoint

Through the native E2B API, this operation is `GET /sandboxes/metrics` (base URL `https://api.e2b.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-sandbox-metrics.md) for the provider-specific parameters and requirements.

