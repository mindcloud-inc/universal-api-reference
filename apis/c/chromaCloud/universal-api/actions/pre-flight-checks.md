# Chroma Cloud: Pre-flight checks

Retrieves pre-flight checks from Chroma Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/chromaCloud/actions/pre-flight-checks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chroma Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chromaCloud/actions/pre-flight-checks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chromaCloud/actions/pre-flight-checks/run', {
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
      "max_batch_size": 1,
      "supports_base64_encoding": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `max_batch_size` | number |  |
| `supports_base64_encoding` | boolean |  |

## Native endpoint

Through the native Chroma Cloud API, this operation is `GET /api/v2/pre-flight-checks` (base URL `https://api.trychroma.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/pre-flight-checks.md) for the provider-specific parameters and requirements.

