# WeSupply: Get Delivery Date Quotes

Retrieves delivery date quotes from WeSupply.

```
POST https://connect.mindcloud.co/v2/universal/apps/weSupply/actions/get-delivery-date-quotes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WeSupply `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weSupply/actions/get-delivery-date-quotes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weSupply/actions/get-delivery-date-quotes/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerCountryCode` | string | no | The destination ISO country code for the quote request. |
| `customerPostalCode` | string | no | The destination postal code for the quote request. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "UPS": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `UPS` | string | Carrier delivery-date quote map returned by WeSupply. |

## Native endpoint

Through the native WeSupply API, this operation is `GET /shippingQuotes` (base URL `https://{{credentials.subdomain}}.labs.wesupply.xyz/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-delivery-date-quotes.md) for the provider-specific parameters and requirements.

