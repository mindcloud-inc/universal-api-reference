# Vincario: OEM VIN Lookup



```
POST https://connect.mindcloud.co/v2/universal/apps/vincario/actions/oem-vin-lookup/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vincario `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vincario/actions/oem-vin-lookup/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "vin": "1HGCM82633A004352"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vincario/actions/oem-vin-lookup/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "vin": "1HGCM82633A004352"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `vin` | string | yes | Vehicle Identification Number. Example: `1HGCM82633A004352`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "balance": {},
      "decode": [
        {}
      ],
      "price": 1,
      "priceCurrency": "string",
      "vin": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `balance` | object |  |
| `decode` | array<object> |  |
| `price` | number |  |
| `priceCurrency` | string |  |
| `vin` | string |  |

## Native endpoint

Through the native Vincario API, this operation is `GET /:apiKey/:controlSum/oem/:vin.:format` (base URL `https://api.vincario.com/3.2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/oem-vin-lookup.md) for the provider-specific parameters and requirements.

