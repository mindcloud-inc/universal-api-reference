# SendBox: Get Payment Profile



```
POST https://connect.mindcloud.co/v2/universal/apps/sendBox/actions/get-payment-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SendBox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendBox/actions/get-payment-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sendBox/actions/get-payment-profile/run', {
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
      "_id": "string",
      "accounts": [
        {}
      ],
      "bvn": "string",
      "credits": 1,
      "credits_account": {},
      "date_created": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "escrow": 1,
      "escrow_account": {},
      "funds": 1,
      "funds_account": {},
      "last_updated": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "phone": "string",
      "user_id": "string",
      "username": "Ava Chen",
      "virtual_bank_accounts": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string |  |
| `accounts` | array<object> |  |
| `bvn` | string |  |
| `credits` | number |  |
| `credits_account` | object |  |
| `date_created` | date |  |
| `email` | string |  |
| `escrow` | number |  |
| `escrow_account` | object |  |
| `funds` | number |  |
| `funds_account` | object |  |
| `last_updated` | date |  |
| `name` | string |  |
| `phone` | string |  |
| `user_id` | string |  |
| `username` | string |  |
| `virtual_bank_accounts` | array<object> |  |

## Native endpoint

Through the native SendBox API, this operation is `GET /payments/profile` (base URL `https://live.sendbox.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-payment-profile.md) for the provider-specific parameters and requirements.

