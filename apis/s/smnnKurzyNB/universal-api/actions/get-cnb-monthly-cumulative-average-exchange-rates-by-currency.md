# Směnné kurzy ČNB: Get CNB Monthly Cumulative Average Exchange Rates by Currency

Retrieves monthly cumulative average exchange rates for a currency from Směnné kurzy ČNB.

```
POST https://connect.mindcloud.co/v2/universal/apps/smnnKurzyNB/actions/get-cnb-monthly-cumulative-average-exchange-rates-by-currency/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Směnné kurzy ČNB `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smnnKurzyNB/actions/get-cnb-monthly-cumulative-average-exchange-rates-by-currency/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "currency": "USD"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smnnKurzyNB/actions/get-cnb-monthly-cumulative-average-exchange-rates-by-currency/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "currency": "USD"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `currency` | string | yes | Example: `USD`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "averages": [
        {
          "amount": 1,
          "average": 1,
          "currencyCode": "string",
          "month": "string",
          "year": 1
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `averages[].amount` | number |  |
| `averages[].average` | number |  |
| `averages[].currencyCode` | string |  |
| `averages[].month` | string |  |
| `averages[].year` | number |  |

## Native endpoint

Through the native Směnné kurzy ČNB API, this operation is `GET /exrates/monthly-cumulative-averages-currency` (base URL `https://api.cnb.cz/cnbapi`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-cnb-monthly-cumulative-average-exchange-rates-by-currency.md) for the provider-specific parameters and requirements.

