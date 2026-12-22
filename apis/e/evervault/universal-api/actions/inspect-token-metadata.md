# Evervault: Inspect Token Metadata

Retrieves metadata for an encrypted token from Evervault.

```
POST https://connect.mindcloud.co/v2/universal/apps/evervault/actions/inspect-token-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Evervault `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/evervault/actions/inspect-token-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/evervault/actions/inspect-token-metadata/run', {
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
      "category": "string",
      "encryptedAt": 1,
      "fingerprint": "string",
      "metadata": {},
      "role": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string |  |
| `encryptedAt` | number |  |
| `fingerprint` | string |  |
| `metadata` | object |  |
| `role` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Evervault API, this operation is `POST /inspect` (base URL `https://api.evervault.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/inspect-token-metadata.md) for the provider-specific parameters and requirements.

