# LimoExpress: Get Extra Fees Pricing

Retrieves extra fee pricing in LimoExpress by currency and vehicle class.

```
POST https://connect.mindcloud.co/v2/universal/apps/limoExpress/actions/get-extra-fees-pricing/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LimoExpress `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/limoExpress/actions/get-extra-fees-pricing/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "currencyId": "string",
    "vehicleClassId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/limoExpress/actions/get-extra-fees-pricing/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "currencyId": "string",
      "vehicleClassId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `currencyId` | string | yes | Currency identifier path parameter. |
| `vehicleClassId` | string | yes | Vehicle class identifier path parameter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "airport_fee": 1,
      "base_price": 1,
      "broken_cup_holder_fee": 1,
      "broken_glass_fee": 1,
      "child_seat_fee": 1,
      "early_late_night_fee": 1,
      "extra_stop_fee": 1,
      "fuel_surcharge_fee": 1,
      "gratuity_percentage": 1,
      "meet_and_greet_fee": 1,
      "red_carpet_fee": 1,
      "rush_hour_fee": 1,
      "smoking_fee": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `airport_fee` | number | Airport fee amount. |
| `base_price` | number | Base fee amount. |
| `broken_cup_holder_fee` | number | Broken cup holder fee amount. |
| `broken_glass_fee` | number | Broken glass fee amount. |
| `child_seat_fee` | number | Child seat fee amount. |
| `early_late_night_fee` | number | Early/late night fee amount. |
| `extra_stop_fee` | number | Extra stop fee amount. |
| `fuel_surcharge_fee` | number | Fuel surcharge fee amount. |
| `gratuity_percentage` | number | Gratuity percentage. |
| `meet_and_greet_fee` | number | Meet and greet fee amount. |
| `red_carpet_fee` | number | Red carpet fee amount. |
| `rush_hour_fee` | number | Rush hour fee amount. |
| `smoking_fee` | number | Smoking fee amount. |

## Native endpoint

Through the native LimoExpress API, this operation is `GET /api/integration/extra-fees-pricing/:currencyId/:vehicleClassId` (base URL `https://api.limoexpress.me`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-extra-fees-pricing.md) for the provider-specific parameters and requirements.

