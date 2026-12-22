# PassKit Coupons: Get Coupon Campaign Analytics



```
POST https://connect.mindcloud.co/v2/universal/apps/passKitCoupons/actions/get-coupon-campaign-analytics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PassKit Coupons `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/passKitCoupons/actions/get-coupon-campaign-analytics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "classId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/passKitCoupons/actions/get-coupon-campaign-analytics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "classId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `classId` | string | yes | Coupon campaign ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "created": 1,
          "custom": 1,
          "deleted": 1,
          "installed": 1,
          "invalidated": 1,
          "name": "Ava Chen",
          "updated": 1
        }
      ],
      "devices": {
        "appleWallet": 1,
        "googlePay": 1,
        "otherWallet": 1
      },
      "period": "string",
      "redeemed": 1,
      "sources": {
        "*": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].created` | number |  |
| `data[].custom` | number |  |
| `data[].deleted` | number |  |
| `data[].installed` | number |  |
| `data[].invalidated` | number |  |
| `data[].name` | string |  |
| `data[].updated` | number |  |
| `devices.appleWallet` | number |  |
| `devices.googlePay` | number |  |
| `devices.otherWallet` | number |  |
| `period` | string |  |
| `redeemed` | number |  |
| `sources.*` | number |  |

## Native endpoint

Through the native PassKit Coupons API, this operation is `GET /coupon/singleUse/campaign/:classId/analytics` (base URL `https://api.pub2.passkit.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-coupon-campaign-analytics.md) for the provider-specific parameters and requirements.

