# Go4Clients: Get SMS Pricing

Retrieves SMS pricing details from Go4Clients.

```
POST https://connect.mindcloud.co/v2/universal/apps/go4Clients/actions/get-sms-pricing/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Go4Clients `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/go4Clients/actions/get-sms-pricing/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/go4Clients/actions/get-sms-pricing/run', {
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
      "country": "string",
      "currency": {
        "alphabeticCode": "string",
        "currencyName": "Ava Chen",
        "entity": "string",
        "exchangeRatePerUsd": 1,
        "numericCode": "string"
      },
      "description": "string",
      "endDate": "string",
      "mcc": "string",
      "mccMncId": 1,
      "mnc": "string",
      "name": "Ava Chen",
      "network": "string",
      "productType": "string",
      "rate": 1,
      "rateDeckId": 1,
      "rateId": 1,
      "startDate": "string",
      "volume": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `country` | string |  |
| `currency.alphabeticCode` | string |  |
| `currency.currencyName` | string |  |
| `currency.entity` | string |  |
| `currency.exchangeRatePerUsd` | number |  |
| `currency.numericCode` | string |  |
| `description` | string |  |
| `endDate` | string |  |
| `mcc` | string |  |
| `mccMncId` | number |  |
| `mnc` | string |  |
| `name` | string |  |
| `network` | string |  |
| `productType` | string |  |
| `rate` | number |  |
| `rateDeckId` | number |  |
| `rateId` | number |  |
| `startDate` | string |  |
| `volume` | number |  |

## Native endpoint

Through the native Go4Clients API, this operation is `GET /api/pricing/v1.0/sms` (base URL `https://cloud.go4clients.com:8580`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sms-pricing.md) for the provider-specific parameters and requirements.

