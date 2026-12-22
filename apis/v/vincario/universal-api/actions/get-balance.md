# Vincario: Get Balance



```
POST https://connect.mindcloud.co/v2/universal/apps/vincario/actions/get-balance/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vincario `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vincario/actions/get-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vincario/actions/get-balance/run', {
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
      "apiOcrVinScanner": 1,
      "apiOemVinLookup": 1,
      "apiStolenCheck": 1,
      "apiVehicleMarketValue": 1,
      "apiVinDecode": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apiOcrVinScanner` | number | Remaining OCR VIN Scanner credits. |
| `apiOemVinLookup` | number | Remaining OEM VIN Lookup credits. |
| `apiStolenCheck` | number | Remaining Stolen Check credits. |
| `apiVehicleMarketValue` | number | Remaining Vehicle Market Value credits. |
| `apiVinDecode` | number | Remaining VIN Decode credits. |

## Native endpoint

Through the native Vincario API, this operation is `GET /:apiKey/:controlSum/balance.:format` (base URL `https://api.vincario.com/3.2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-balance.md) for the provider-specific parameters and requirements.

