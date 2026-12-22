# RandomFox: Get Random Fox



```
POST https://connect.mindcloud.co/v2/universal/apps/randomFox/actions/get-random-fox/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RandomFox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/randomFox/actions/get-random-fox/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/randomFox/actions/get-random-fox/run', {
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
      "image": "string",
      "link": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `image` | string | Direct URL of the random fox image. |
| `link` | string | RandomFox page URL for the returned image. |

## Native endpoint

Through the native RandomFox API, this operation is `GET /floof/` (base URL `https://randomfox.ca`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-random-fox.md) for the provider-specific parameters and requirements.

