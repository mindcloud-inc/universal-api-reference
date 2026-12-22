# Gift Up: Redeem Gift Card



```
POST https://connect.mindcloud.co/v2/universal/apps/giftUp/actions/redeem-gift-card/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gift Up `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/giftUp/actions/redeem-gift-card/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "code": "UQEZL"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/giftUp/actions/redeem-gift-card/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "code": "UQEZL"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `code` | string | yes | Example: `UQEZL`. |
| `amount` | number | no |  |
| `units` | number | no |  |
| `reason` | string | no |  |
| `locationId` | string | no |  |
| `metadata` | object | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "redeemedAmount": 1,
      "redeemedUnits": 1,
      "remainingCredit": 1,
      "remainingUnits": 1,
      "transactionId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `redeemedAmount` | number |  |
| `redeemedUnits` | number |  |
| `remainingCredit` | number |  |
| `remainingUnits` | number |  |
| `transactionId` | string |  |

## Native endpoint

Through the native Gift Up API, this operation is `POST /gift-cards/:code/redeem` (base URL `https://api.giftup.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/redeem-gift-card.md) for the provider-specific parameters and requirements.

