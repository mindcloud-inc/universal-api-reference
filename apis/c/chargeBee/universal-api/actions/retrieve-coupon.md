# ChargeBee: Retrieve Coupon

Retrieves a coupon from ChargeBee.

```
POST https://connect.mindcloud.co/v2/universal/apps/chargeBee/actions/retrieve-coupon/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChargeBee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chargeBee/actions/retrieve-coupon/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "coupon_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chargeBee/actions/retrieve-coupon/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "coupon_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `coupon_id` | string | yes | The Chargebee coupon identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": 1,
      "discount_type": "string",
      "duration_type": "string",
      "id": "string",
      "name": "Ava Chen",
      "object": "string",
      "status": "string",
      "updated_at": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | number |  |
| `discount_type` | string |  |
| `duration_type` | string |  |
| `id` | string |  |
| `name` | string |  |
| `object` | string |  |
| `status` | string |  |
| `updated_at` | number |  |

## Native endpoint

Through the native ChargeBee API, this operation is `GET coupons/:coupon_id` (base URL `https://{{credentials.baseUrl}}.chargebee.com/api/v2/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-coupon.md) for the provider-specific parameters and requirements.

