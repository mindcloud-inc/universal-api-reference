# Fliqr AI: List Account Admins

Retrieves account admins from Fliqr AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/fliqrAI/actions/list-account-admins/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fliqr AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fliqrAI/actions/list-account-admins/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fliqrAI/actions/list-account-admins/run', {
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
      "email": "ava@example.com",
      "firstName": "Ava",
      "fullName": "Ava Chen",
      "googleBmId": "string",
      "id": "string",
      "instagramId": "string",
      "lastName": "Chen",
      "messengerId": "string",
      "profilePic": "string",
      "smsId": "string",
      "telegramId": "string",
      "viberId": "string",
      "whatsappId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string |  |
| `firstName` | string |  |
| `fullName` | string |  |
| `googleBmId` | string |  |
| `id` | string |  |
| `instagramId` | string |  |
| `lastName` | string |  |
| `messengerId` | string |  |
| `profilePic` | string |  |
| `smsId` | string |  |
| `telegramId` | string |  |
| `viberId` | string |  |
| `whatsappId` | string |  |

## Native endpoint

Through the native Fliqr AI API, this operation is `GET /accounts/admins` (base URL `https://app.fliqr.ai/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-account-admins.md) for the provider-specific parameters and requirements.

