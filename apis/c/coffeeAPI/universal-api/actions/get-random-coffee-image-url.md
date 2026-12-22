# Coffee API: Get Random Coffee Image URL



```
POST https://connect.mindcloud.co/v2/universal/apps/coffeeAPI/actions/get-random-coffee-image-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Coffee API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coffeeAPI/actions/get-random-coffee-image-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coffeeAPI/actions/get-random-coffee-image-url/run', {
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
      "file": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `file` | string | Provider-hosted URL of a random coffee image. |

## Native endpoint

Through the native Coffee API API, this operation is `GET /random.json` (base URL `https://coffee.alexflipnote.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-random-coffee-image-url.md) for the provider-specific parameters and requirements.

