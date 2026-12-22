# redirect.pizza: Test Redirects



```
POST https://connect.mindcloud.co/v2/universal/apps/redirectpizza/actions/test-redirects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a redirect.pizza `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/redirectpizza/actions/test-redirects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/redirectpizza/actions/test-redirects/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | URL to test. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "duration": 1,
      "error": "string",
      "explanation": "string",
      "headers": {},
      "nextTestUrl": "https://example.com",
      "redirect": {},
      "status": "string",
      "statusCode": 1,
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `duration` | number |  |
| `error` | string |  |
| `explanation` | string |  |
| `headers` | object |  |
| `nextTestUrl` | string |  |
| `redirect` | object |  |
| `status` | string |  |
| `statusCode` | number |  |
| `url` | string |  |

## Native endpoint

Through the native redirect.pizza API, this operation is `GET /api/v1/tester` (base URL `https://redirect.pizza`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/test-redirects.md) for the provider-specific parameters and requirements.

