# Unkey: Apply multiple rate limit checks

Applies multiple rate limit checks in Unkey.

```
POST https://connect.mindcloud.co/v2/universal/apps/unkey/actions/apply-multiple-rate-limit-checks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Unkey `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/unkey/actions/apply-multiple-rate-limit-checks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/unkey/actions/apply-multiple-rate-limit-checks/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "limits": [
          [
            {}
          ]
        ],
        "passed": true
      },
      "meta": {
        "requestId": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object |  |
| `data.limits[]` | array<object> |  |
| `data.limits[].identifier` | string |  |
| `data.limits[].limit` | number |  |
| `data.limits[].namespace` | string |  |
| `data.limits[].overrideId` | string |  |
| `data.limits[].passed` | boolean |  |
| `data.limits[].remaining` | number |  |
| `data.limits[].reset` | number |  |
| `data.passed` | boolean |  |
| `meta` | object |  |
| `meta.requestId` | string |  |

## Native endpoint

Through the native Unkey API, this operation is `POST /v2/ratelimit.multiLimit` (base URL `https://api.unkey.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/apply-multiple-rate-limit-checks.md) for the provider-specific parameters and requirements.

