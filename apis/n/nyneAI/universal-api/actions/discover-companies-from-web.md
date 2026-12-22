# Nyne AI: Discover Companies From Web

Finds companies from web research in Nyne AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/nyneAI/actions/discover-companies-from-web/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nyne AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nyneAI/actions/discover-companies-from-web/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nyneAI/actions/discover-companies-from-web/run', {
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
      "companies": [
        {}
      ],
      "created_on": "2026-05-07T12:00:00.000Z",
      "message": "string",
      "request_id": "string",
      "results": [
        {}
      ],
      "status": "string",
      "success": true,
      "timestamp": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `companies` | array<object> | Discovered companies when available. |
| `created_on` | date | Job creation timestamp. |
| `message` | string | Provider status message. |
| `request_id` | string | Nyne request identifier. |
| `results` | array<object> | Discovery results when available. |
| `status` | string | Processing status. |
| `success` | boolean | Whether the request was accepted. |
| `timestamp` | date | Response timestamp. |

## Native endpoint

Through the native Nyne AI API, this operation is `POST /company/discovery` (base URL `https://api.nyne.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/discover-companies-from-web.md) for the provider-specific parameters and requirements.

