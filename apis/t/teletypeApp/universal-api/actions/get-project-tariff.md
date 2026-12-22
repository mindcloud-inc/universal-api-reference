# Teletype App: Get Project Tariff

Retrieves project tariff from Teletype App.

```
POST https://connect.mindcloud.co/v2/universal/apps/teletypeApp/actions/get-project-tariff/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Teletype App `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teletypeApp/actions/get-project-tariff/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/teletypeApp/actions/get-project-tariff/run', {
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
      "active": true,
      "autopayAmount": 1,
      "autopayBalance": 1,
      "autopayEnabled": true,
      "balance": {},
      "dailyPayment": 1,
      "dailyPaymentByPrice": 1,
      "options": {},
      "packagePrice": [
        {}
      ],
      "packages": [
        {}
      ],
      "paid": true,
      "project": {},
      "promoDaysGranted": 1,
      "promoDaysRemain": 1,
      "promoEndDate": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `autopayAmount` | number |  |
| `autopayBalance` | number |  |
| `autopayEnabled` | boolean |  |
| `balance` | object |  |
| `dailyPayment` | number |  |
| `dailyPaymentByPrice` | number |  |
| `options` | object |  |
| `packagePrice` | array<object> |  |
| `packages` | array<object> |  |
| `paid` | boolean |  |
| `project` | object |  |
| `promoDaysGranted` | number |  |
| `promoDaysRemain` | number |  |
| `promoEndDate` | object |  |

## Native endpoint

Through the native Teletype App API, this operation is `GET /project/tariff` (base URL `https://api.teletype.app/public/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project-tariff.md) for the provider-specific parameters and requirements.

