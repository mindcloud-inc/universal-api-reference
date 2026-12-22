# Microsoft 365: Get My Profile

Retrieves your Microsoft 365 profile.

```
POST https://connect.mindcloud.co/v2/universal/apps/microsoft365/actions/get-my-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft 365 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoft365/actions/get-my-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoft365/actions/get-my-profile/run', {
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
      "businessPhones": [
        "string"
      ],
      "displayName": "Ava Chen",
      "givenName": "Ava Chen",
      "id": "string",
      "jobTitle": "string",
      "mail": "string",
      "mobilePhone": "string",
      "officeLocation": "string",
      "preferredLanguage": "string",
      "surname": "Ava Chen",
      "userPrincipalName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `businessPhones` | array<string> | Business phone numbers for the signed-in user. |
| `displayName` | string | Display name of the signed-in user. |
| `givenName` | string | Given name of the signed-in user. |
| `id` | string | Unique ID of the signed-in user. |
| `jobTitle` | string | Job title of the signed-in user. |
| `mail` | string | Primary email address of the signed-in user. |
| `mobilePhone` | string | Mobile phone number of the signed-in user. |
| `officeLocation` | string | Office location of the signed-in user. |
| `preferredLanguage` | string | Preferred language of the signed-in user. |
| `surname` | string | Surname of the signed-in user. |
| `userPrincipalName` | string | User principal name of the signed-in user. |

## Native endpoint

Through the native Microsoft 365 API, this operation is `GET /v1.0/me` (base URL `https://graph.microsoft.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-my-profile.md) for the provider-specific parameters and requirements.

