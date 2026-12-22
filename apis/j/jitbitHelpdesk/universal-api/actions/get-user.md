# Jitbit Helpdesk: Get User



```
POST https://connect.mindcloud.co/v2/universal/apps/jitbitHelpdesk/actions/get-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Jitbit Helpdesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jitbitHelpdesk/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jitbitHelpdesk/actions/get-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | number | yes | Jitbit user ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "companyId": 1,
      "companyName": "Ava Chen",
      "disabled": true,
      "email": "ava@example.com",
      "firstName": "Ava",
      "fullName": "Ava Chen",
      "isAdmin": true,
      "isTech": true,
      "lastName": "Chen",
      "lastSeen": "string",
      "sendEmail": true,
      "userId": 1,
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `companyId` | number | Company ID when present. |
| `companyName` | string | Company name when present. |
| `disabled` | boolean | Whether the user is disabled. |
| `email` | string | Email address. |
| `firstName` | string | First name. |
| `fullName` | string | Full name. |
| `isAdmin` | boolean | Whether the user is an administrator. |
| `isTech` | boolean | Whether the user is a technician. |
| `lastName` | string | Last name. |
| `lastSeen` | string | Last seen timestamp. |
| `sendEmail` | boolean | Whether email sending is enabled. |
| `userId` | number | User ID. |
| `username` | string | Username. |

## Native endpoint

Through the native Jitbit Helpdesk API, this operation is `GET /User` (base URL `{{credentials.helpdeskBaseUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user.md) for the provider-specific parameters and requirements.

