# EmailVerify.io: Check Account Balance

Retrieves account balance details from EmailVerify.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/emailVerifyio/actions/check-account-balance/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EmailVerify.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emailVerifyio/actions/check-account-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/emailVerifyio/actions/check-account-balance/run', {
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
      "apiStatus": "string",
      "bonusCredits": 1,
      "dailyCreditsLimit": 1,
      "remainingCredits": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apiStatus` | string | Whether the EmailVerify.io API is enabled. |
| `bonusCredits` | number | Bonus credits currently available. |
| `dailyCreditsLimit` | number | Daily credit cap for the account. |
| `remainingCredits` | number | Remaining verification credits. |

## Native endpoint

Through the native EmailVerify.io API, this operation is `GET /check-account-balance/` (base URL `https://app.emailverify.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-account-balance.md) for the provider-specific parameters and requirements.

