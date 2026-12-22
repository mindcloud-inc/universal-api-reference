# MailUp: Get Authentication Details

Retrieves authenticated user and console details from MailUp.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailUp/actions/get-authentication-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MailUp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailUp/actions/get-authentication-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailUp/actions/get-authentication-details/run', {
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
      "autoRenewal": true,
      "company": "string",
      "creditsByList": [
        {}
      ],
      "email": "ava@example.com",
      "expiryDate": "string",
      "isTrial": true,
      "lang": "string",
      "plan": 1,
      "totalCredits": 1,
      "uID": "string",
      "url": "https://example.com",
      "username": "Ava Chen",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `autoRenewal` | boolean |  |
| `company` | string |  |
| `creditsByList` | array<object> |  |
| `email` | string |  |
| `expiryDate` | string |  |
| `isTrial` | boolean |  |
| `lang` | string |  |
| `plan` | number |  |
| `totalCredits` | number |  |
| `uID` | string |  |
| `url` | string |  |
| `username` | string |  |
| `version` | string |  |

## Native endpoint

Through the native MailUp API, this operation is `GET Console/Authentication/Details` (base URL `https://services.mailup.com/API/v1.1/Rest/ConsoleService.svc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-authentication-details.md) for the provider-specific parameters and requirements.

