# MailUp: Get Authentication Info

Retrieves authenticated user and console info from MailUp.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailUp/actions/get-authentication-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MailUp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailUp/actions/get-authentication-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailUp/actions/get-authentication-info/run', {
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
      "accountName": "Ava Chen",
      "company": "string",
      "expiryDate": "string",
      "isTrial": true,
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
| `accountName` | string |  |
| `company` | string |  |
| `expiryDate` | string |  |
| `isTrial` | boolean |  |
| `uID` | string |  |
| `url` | string |  |
| `username` | string |  |
| `version` | string |  |

## Native endpoint

Through the native MailUp API, this operation is `GET Console/Authentication/Info` (base URL `https://services.mailup.com/API/v1.1/Rest/ConsoleService.svc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-authentication-info.md) for the provider-specific parameters and requirements.

