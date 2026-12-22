# Scrapeless: Get User Info

Retrieves user information from Scrapeless.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapeless/actions/get-user-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scrapeless `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapeless/actions/get-user-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapeless/actions/get-user-info/run', {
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
      "credits": "string",
      "excessCredits": "string",
      "plan": {
        "credits": "string",
        "endAt": "string",
        "price": 1,
        "status": 1,
        "usage": 1
      },
      "status": 1,
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `credits` | string | The user's account balance as a string. |
| `excessCredits` | string | The user's remaining credits (if applicable), as a string. |
| `plan` | object | Details about the user's subscription plan. |
| `plan.credits` | string | Remaining balance within the subscription plan, as a string. |
| `plan.endAt` | string | Subscription plan expiry date in ISO 8601 format. |
| `plan.price` | number | The price of the subscription plan, as a number. |
| `plan.status` | number | The status of the subscription plan (0 for inactive). |
| `plan.usage` | number | The current usage of the subscription plan, as a number. |
| `status` | number | General user status (1 for active users). |
| `userId` | string | The unique identifier of the user. |

## Native endpoint

Through the native Scrapeless API, this operation is `GET /api/v1/me` (base URL `https://api.scrapeless.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-info.md) for the provider-specific parameters and requirements.

