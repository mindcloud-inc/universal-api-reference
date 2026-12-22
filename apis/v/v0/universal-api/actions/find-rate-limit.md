# v0: Find Rate Limit

Retrieves rate limit details from v0.

```
POST https://connect.mindcloud.co/v2/universal/apps/v0/actions/find-rate-limit/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a v0 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/v0/actions/find-rate-limit/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/v0/actions/find-rate-limit/run', {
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
| `scope` | string | no | The scope to inspect for rate limit information. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dailyLimit": {
        "isWithinGracePeriod": true,
        "limit": 1,
        "remaining": 1,
        "reset": 1
      },
      "limit": 1,
      "remaining": 1,
      "reset": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dailyLimit.isWithinGracePeriod` | boolean |  |
| `dailyLimit.limit` | number |  |
| `dailyLimit.remaining` | number |  |
| `dailyLimit.reset` | number |  |
| `limit` | number |  |
| `remaining` | number |  |
| `reset` | number |  |

## Native endpoint

Through the native v0 API, this operation is `GET /v1/rate-limits` (base URL `https://api.v0.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-rate-limit.md) for the provider-specific parameters and requirements.

