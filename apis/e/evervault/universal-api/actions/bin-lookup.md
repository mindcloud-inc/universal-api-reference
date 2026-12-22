# Evervault: BIN Lookup

Retrieves BIN lookup details from Evervault.

```
POST https://connect.mindcloud.co/v2/universal/apps/evervault/actions/bin-lookup/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Evervault `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/evervault/actions/bin-lookup/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/evervault/actions/bin-lookup/run', {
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
      "brand": "string",
      "country": "string",
      "createdAt": 1,
      "currency": "string",
      "fastFunds": {},
      "funding": "string",
      "id": "string",
      "issuer": "string",
      "productName": "Ava Chen",
      "segment": "string",
      "threeDS": {},
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `brand` | string |  |
| `country` | string |  |
| `createdAt` | number |  |
| `currency` | string |  |
| `fastFunds` | object |  |
| `funding` | string |  |
| `id` | string |  |
| `issuer` | string |  |
| `productName` | string |  |
| `segment` | string |  |
| `threeDS` | object |  |
| `type` | string |  |

## Native endpoint

Through the native Evervault API, this operation is `POST /payments/bin-lookups` (base URL `https://api.evervault.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/bin-lookup.md) for the provider-specific parameters and requirements.

