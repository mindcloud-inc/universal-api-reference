# ReferralHero: Create Coupon Group

Creates a coupon group in ReferralHero.

```
POST https://connect.mindcloud.co/v2/universal/apps/referralHero/actions/create-coupon-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ReferralHero `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/referralHero/actions/create-coupon-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "uuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/referralHero/actions/create-coupon-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "uuid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `active` | boolean | no | Whether the coupon group is active. |
| `coupons[]` | array<string> | no | Coupon codes to include in the group. Accepts multiple values as an array. |
| `name` | string | yes | Coupon group name. |
| `uuid` | string | yes | ReferralHero list UUID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "available": true,
      "code": "string",
      "createdAt": 1,
      "emailId": "ava@example.com",
      "sentAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `available` | boolean |  |
| `code` | string |  |
| `createdAt` | number |  |
| `emailId` | string |  |
| `sentAt` | string |  |

## Native endpoint

Through the native ReferralHero API, this operation is `POST /lists/:uuid/coupon_groups` (base URL `https://app.referralhero.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-coupon-group.md) for the provider-specific parameters and requirements.

