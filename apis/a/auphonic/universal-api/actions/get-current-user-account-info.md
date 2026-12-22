# Auphonic: Get Current User Account Info

Retrieves current user account info from Auphonic.

```
POST https://connect.mindcloud.co/v2/universal/apps/auphonic/actions/get-current-user-account-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Auphonic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/auphonic/actions/get-current-user-account-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/auphonic/actions/get-current-user-account-info/run', {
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
      "credits": 1,
      "dateJoined": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "errorEmail": true,
      "lowCreditsEmail": true,
      "lowCreditsThreshold": 1,
      "notificationEmail": true,
      "onetimeCredits": 1,
      "rechargeDate": "2026-05-07T12:00:00.000Z",
      "rechargeRecurringCredits": 1,
      "recurringCredits": 1,
      "userId": "string",
      "username": "Ava Chen",
      "warningEmail": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `credits` | number |  |
| `dateJoined` | date |  |
| `email` | string |  |
| `errorEmail` | boolean |  |
| `lowCreditsEmail` | boolean |  |
| `lowCreditsThreshold` | number |  |
| `notificationEmail` | boolean |  |
| `onetimeCredits` | number |  |
| `rechargeDate` | date |  |
| `rechargeRecurringCredits` | number |  |
| `recurringCredits` | number |  |
| `userId` | string |  |
| `username` | string |  |
| `warningEmail` | boolean |  |

## Native endpoint

Through the native Auphonic API, this operation is `GET /user.json` (base URL `https://auphonic.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-user-account-info.md) for the provider-specific parameters and requirements.

