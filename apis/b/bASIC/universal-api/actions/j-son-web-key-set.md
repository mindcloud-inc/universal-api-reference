# BASIC: JSON Web Key Set

Retrieves the JSON Web Key Set from BASIC.

```
POST https://connect.mindcloud.co/v2/universal/apps/bASIC/actions/j-son-web-key-set/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BASIC `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bASIC/actions/j-son-web-key-set/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bASIC/actions/j-son-web-key-set/run', {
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
      "keys": [
        {
          "alg": "string",
          "e": "string",
          "kid": "string",
          "kty": "string",
          "n": "string",
          "use": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `keys[].alg` | string |  |
| `keys[].e` | string |  |
| `keys[].kid` | string |  |
| `keys[].kty` | string |  |
| `keys[].n` | string |  |
| `keys[].use` | string |  |

## Native endpoint

Through the native BASIC API, this operation is `GET /auth/.well-known/jwks.json` (base URL `https://api.basic.tech`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/j-son-web-key-set.md) for the provider-specific parameters and requirements.

