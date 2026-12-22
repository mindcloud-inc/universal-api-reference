# Dialpad: List Users

Retrieves company user records from Dialpad.

```
POST https://connect.mindcloud.co/v2/universal/apps/dialpad/actions/list-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dialpad `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dialpad/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dialpad/actions/list-users/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cursor` | string | no | A token used to return the next page of a previous request. Use the cursor provided in the previous response. |
| `state` | string | no | Filter results by the specified user state. |
| `company_admin` | boolean | no | If provided, filter results to company admins or non-company admins. |
| `email` | string | no | The user's email. |
| `number` | string | no | The user's phone number. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "displayName": "Ava Chen",
      "emails": [
        "ava@example.com"
      ],
      "firstName": "Ava",
      "id": "string",
      "imageUrl": "https://example.com",
      "internationalDialingEnabled": true,
      "isAdmin": true,
      "isSuperAdmin": true,
      "lastName": "Chen",
      "license": "string",
      "officeId": "string",
      "phoneNumbers": [
        "string"
      ],
      "state": "string",
      "timezone": "string",
      "voicemail": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `displayName` | string |  |
| `emails` | array<string> |  |
| `firstName` | string |  |
| `id` | string |  |
| `imageUrl` | string |  |
| `internationalDialingEnabled` | boolean |  |
| `isAdmin` | boolean |  |
| `isSuperAdmin` | boolean |  |
| `lastName` | string |  |
| `license` | string |  |
| `officeId` | string |  |
| `phoneNumbers` | array<string> |  |
| `state` | string |  |
| `timezone` | string |  |
| `voicemail` | object |  |

## Native endpoint

Through the native Dialpad API, this operation is `GET /users` (base URL `https://dialpad.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-users.md) for the provider-specific parameters and requirements.

