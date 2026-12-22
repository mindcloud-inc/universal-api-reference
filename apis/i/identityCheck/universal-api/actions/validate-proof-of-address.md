# IdentityCheck: Validate Proof Of Address



```
POST https://connect.mindcloud.co/v2/universal/apps/identityCheck/actions/validate-proof-of-address/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IdentityCheck `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/identityCheck/actions/validate-proof-of-address/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/identityCheck/actions/validate-proof-of-address/run', {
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
      "valid": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `valid` | boolean |  |

## Native endpoint

Through the native IdentityCheck API, this operation is `POST /public/poa-check` (base URL `https://identity.stackgo.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-proof-of-address.md) for the provider-specific parameters and requirements.

