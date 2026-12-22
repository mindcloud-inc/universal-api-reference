# FraudSentinel: Get IP Risk



```
POST https://connect.mindcloud.co/v2/universal/apps/fraudSentinel/actions/get-ip-risk/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FraudSentinel `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fraudSentinel/actions/get-ip-risk/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ip": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fraudSentinel/actions/get-ip-risk/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ip": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ip` | string | yes | IP address to evaluate for fraud risk. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "flag": "string",
      "geo": "string",
      "ip": "string",
      "timestamp": 1,
      "userAgent": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `flag` | string |  |
| `geo` | string |  |
| `ip` | string |  |
| `timestamp` | number |  |
| `userAgent` | string |  |

## Native endpoint

Through the native FraudSentinel API, this operation is `POST /api/sentinel.json` (base URL `https://api.clickfreeze.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ip-risk.md) for the provider-specific parameters and requirements.

