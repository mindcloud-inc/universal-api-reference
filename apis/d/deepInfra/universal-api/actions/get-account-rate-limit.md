# Deep Infra: Get Account Rate Limit



```
POST https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/get-account-rate-limit/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deep Infra `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/get-account-rate-limit/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/get-account-rate-limit/run', {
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
      "limit": 1,
      "remaining": 1,
      "requests_per_minute": 1,
      "reset": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `limit` | number | Configured account rate limit. |
| `remaining` | number | Remaining requests in the current window when returned. |
| `requests_per_minute` | number | Requests-per-minute limit when returned by the provider. |
| `reset` | string | Rate limit reset time or window when returned. |

## Native endpoint

Through the native Deep Infra API, this operation is `GET /v1/me/rate_limit` (base URL `https://api.deepinfra.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account-rate-limit.md) for the provider-specific parameters and requirements.

