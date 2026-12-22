# SalesDrive: List Currency Rates

Retrieves current currency rates from SalesDrive.

```
POST https://connect.mindcloud.co/v2/universal/apps/salesDrive/actions/list-currency-rates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SalesDrive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesDrive/actions/list-currency-rates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/salesDrive/actions/list-currency-rates/run', {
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
      "abbreviation": "string",
      "code": "string",
      "rate": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `abbreviation` | string | Currency symbol or abbreviation. |
| `code` | string | Currency code. |
| `rate` | number | Currency rate. |

## Native endpoint

Through the native SalesDrive API, this operation is `GET /api/currencies/` (base URL `https://{{credentials.account}}.salesdrive.me`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-currency-rates.md) for the provider-specific parameters and requirements.

