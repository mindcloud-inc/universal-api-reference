# Diabolocom: Detect Satisfaction Factors

Creates a satisfaction factor detection job in Diabolocom.

```
POST https://connect.mindcloud.co/v2/universal/apps/diabolocom/actions/detect-satisfaction-factors/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Diabolocom `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/diabolocom/actions/detect-satisfaction-factors/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/diabolocom/actions/detect-satisfaction-factors/run', {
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
      "correlation_id": "string",
      "job_id": "string",
      "job_status_endpoint_url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `correlation_id` | string |  |
| `job_id` | string |  |
| `job_status_endpoint_url` | string |  |

## Native endpoint

Through the native Diabolocom API, this operation is `POST /api/job/text-tasks` (base URL `https://api.diabolocom.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/detect-satisfaction-factors.md) for the provider-specific parameters and requirements.

