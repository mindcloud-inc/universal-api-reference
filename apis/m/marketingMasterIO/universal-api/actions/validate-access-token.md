# Marketing Master IO: Validate Access Token

Validates an access token in Marketing Master IO.

```
POST https://connect.mindcloud.co/v2/universal/apps/marketingMasterIO/actions/validate-access-token/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Marketing Master IO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/marketingMasterIO/actions/validate-access-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/marketingMasterIO/actions/validate-access-token/run', {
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
      "notice": "string",
      "status": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `notice` | string | Validation result message returned by MMIO. |
| `status` | boolean | Whether the supplied access token is valid. |

## Native endpoint

Through the native Marketing Master IO API, this operation is `GET /v1/authenticate` (base URL `https://api.marketingmaster.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-access-token.md) for the provider-specific parameters and requirements.

