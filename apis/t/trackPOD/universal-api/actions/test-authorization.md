# Track-POD: Test Authorization

Retrieves authorization and rate limit status from Track-POD.

```
POST https://connect.mindcloud.co/v2/universal/apps/trackPOD/actions/test-authorization/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Track-POD `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trackPOD/actions/test-authorization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trackPOD/actions/test-authorization/run', {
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
| `response` | string | Track-POD returns ok when the API key is valid and the request is within rate limits. |

## Native endpoint

Through the native Track-POD API, this operation is `GET /Test` (base URL `https://api.track-pod.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/test-authorization.md) for the provider-specific parameters and requirements.

