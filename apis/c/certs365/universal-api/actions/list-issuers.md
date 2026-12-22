# Certs 365: List Issuers

Retrieves issuer details from Certs 365.

```
POST https://connect.mindcloud.co/v2/universal/apps/certs365/actions/list-issuers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Certs 365 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/certs365/actions/list-issuers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/certs365/actions/list-issuers/run', {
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
      "activeIssuers": 1,
      "allIssuers": 1,
      "code": 1,
      "data": [
        {}
      ],
      "inactiveIssuers": 1,
      "message": "string",
      "pendingIssuers": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activeIssuers` | number |  |
| `allIssuers` | number |  |
| `code` | number |  |
| `data` | array<object> |  |
| `inactiveIssuers` | number |  |
| `message` | string |  |
| `pendingIssuers` | number |  |
| `status` | string |  |

## Native endpoint

Through the native Certs 365 API, this operation is `GET /api/get-all-issuers/` (base URL `https://api1.certs365.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-issuers.md) for the provider-specific parameters and requirements.

