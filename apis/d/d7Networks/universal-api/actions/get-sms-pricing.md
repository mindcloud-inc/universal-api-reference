# D7 Networks: Get SMS Pricing

Retrieves SMS pricing details from D7 Networks.

```
POST https://connect.mindcloud.co/v2/universal/apps/d7Networks/actions/get-sms-pricing/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a D7 Networks `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/d7Networks/actions/get-sms-pricing/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/d7Networks/actions/get-sms-pricing/run', {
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
| `countryIso` | string | no | Optional ISO Alpha-2 country code, such as US or AE. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "countryIso": "string",
      "price": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `countryIso` | string | Country ISO code. |
| `price` | number | SMS price for the country. |

## Native endpoint

Through the native D7 Networks API, this operation is `GET /messages/v1/sms/pricing` (base URL `https://api.d7networks.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sms-pricing.md) for the provider-specific parameters and requirements.

