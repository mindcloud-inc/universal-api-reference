# NetLicensing: Create Token

Creates a new token in NetLicensing.

```
POST https://connect.mindcloud.co/v2/universal/apps/netLicensing/actions/create-token/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NetLicensing `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/netLicensing/actions/create-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/netLicensing/actions/create-token/run', {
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
      "active": "string",
      "apiKeyRole": "string",
      "licenseeNumber": "string",
      "lists": {},
      "number": "string",
      "shopURL": "https://example.com",
      "tokenType": "string",
      "type": "string",
      "vendorNumber": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | string |  |
| `apiKeyRole` | string |  |
| `licenseeNumber` | string |  |
| `lists` | object |  |
| `number` | string |  |
| `shopURL` | string |  |
| `tokenType` | string |  |
| `type` | string |  |
| `vendorNumber` | string |  |

## Native endpoint

Through the native NetLicensing API, this operation is `POST /token` (base URL `https://go.netlicensing.io/core/v2/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-token.md) for the provider-specific parameters and requirements.

