# Evervault: Decrypt Data

Decrypts previously encrypted data with Evervault.

```
POST https://connect.mindcloud.co/v2/universal/apps/evervault/actions/decrypt-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Evervault `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/evervault/actions/decrypt-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/evervault/actions/decrypt-data/run', {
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
      "data": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Decrypted JSON payload. Shape follows input payload. |

## Native endpoint

Through the native Evervault API, this operation is `POST /decrypt` (base URL `https://api.evervault.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/decrypt-data.md) for the provider-specific parameters and requirements.

