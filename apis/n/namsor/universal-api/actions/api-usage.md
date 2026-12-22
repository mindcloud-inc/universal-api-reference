# Namsor: Api Usage

Retrieves current Namsor API usage details.

```
POST https://connect.mindcloud.co/v2/universal/apps/namsor/actions/api-usage/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Namsor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/namsor/actions/api-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/namsor/actions/api-usage/run', {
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
      "billingPeriod": {},
      "overageCurrency": "string",
      "overageExclTax": 1,
      "overageInclTax": 1,
      "overageInclTaxAfterDiscount": 1,
      "overageQuantity": 1,
      "subscription": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billingPeriod` | object |  |
| `overageCurrency` | string |  |
| `overageExclTax` | number |  |
| `overageInclTax` | number |  |
| `overageInclTaxAfterDiscount` | number |  |
| `overageQuantity` | number |  |
| `subscription` | object |  |

## Native endpoint

Through the native Namsor API, this operation is `GET /api2/json/apiUsage` (base URL `https://v2.namsor.com/NamSorAPIv2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/api-usage.md) for the provider-specific parameters and requirements.

