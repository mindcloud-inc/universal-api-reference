# Twilio: Get Messaging Pricing Country

Retrieves messaging pricing for a country from Twilio.

```
POST https://connect.mindcloud.co/v2/universal/apps/twilio/actions/get-messaging-pricing-country/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Twilio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/twilio/actions/get-messaging-pricing-country/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "isoCountry": "US"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/twilio/actions/get-messaging-pricing-country/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "isoCountry": "US"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `isoCountry` | string | yes | Default: `US`. Example: `US`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "country": "string",
      "inboundSmsPrices": [
        {
          "basePrice": "string",
          "currentPrice": "string",
          "numberType": "string"
        }
      ],
      "isoCountry": "string",
      "outboundSmsPrices": [
        {
          "carrier": "string",
          "mcc": "string",
          "mnc": "string",
          "prices": [
            {
              "basePrice": "string",
              "currentPrice": "string",
              "numberType": "string"
            }
          ]
        }
      ],
      "priceUnit": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `country` | string |  |
| `inboundSmsPrices[].basePrice` | string |  |
| `inboundSmsPrices[].currentPrice` | string |  |
| `inboundSmsPrices[].numberType` | string |  |
| `isoCountry` | string |  |
| `outboundSmsPrices[].carrier` | string |  |
| `outboundSmsPrices[].mcc` | string |  |
| `outboundSmsPrices[].mnc` | string |  |
| `outboundSmsPrices[].prices[].basePrice` | string |  |
| `outboundSmsPrices[].prices[].currentPrice` | string |  |
| `outboundSmsPrices[].prices[].numberType` | string |  |
| `priceUnit` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Twilio API, this operation is `GET https://pricing.twilio.com/v1/Messaging/Countries/:IsoCountry` (base URL `https://api.twilio.com/2010-04-01`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-messaging-pricing-country.md) for the provider-specific parameters and requirements.

