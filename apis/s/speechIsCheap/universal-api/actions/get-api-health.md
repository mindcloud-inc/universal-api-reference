# Speech is Cheap: Get API Health

Retrieves Speech is Cheap API health status.

```
POST https://connect.mindcloud.co/v2/universal/apps/speechIsCheap/actions/get-api-health/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Speech is Cheap `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/speechIsCheap/actions/get-api-health/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/speechIsCheap/actions/get-api-health/run', {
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
      "response": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `response` | string | Plain-text health response from the API. Runtime value was Healthy. |

## Native endpoint

Through the native Speech is Cheap API, this operation is `GET /jobs/health` (base URL `https://api.speechischeap.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-api-health.md) for the provider-specific parameters and requirements.

