# Nexiopay: View currency conversion rates



```
POST https://connect.mindcloud.co/v2/universal/apps/nexiopay/actions/view-currency-conversion-rates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nexiopay `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nexiopay/actions/view-currency-conversion-rates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nexiopay/actions/view-currency-conversion-rates/run', {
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
      "currency": "string",
      "merchantId": "string",
      "rate": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currency` | string | Currency code. |
| `merchantId` | string | Nexio merchant ID. |
| `rate` | number | Conversion rate. |

## Native endpoint

Through the native Nexiopay API, this operation is `GET /pay/v3/conversionRates` (base URL `https://api.nexiopaysandbox.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/view-currency-conversion-rates.md) for the provider-specific parameters and requirements.

