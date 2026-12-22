# LoginRadius: Retrieve User

Retrieves a user profile from LoginRadius.

```
POST https://connect.mindcloud.co/v2/universal/apps/loginRadius/actions/retrieve-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LoginRadius `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loginRadius/actions/retrieve-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accessToken": "Access token"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loginRadius/actions/retrieve-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accessToken": "Access token"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accessToken` | string | yes | Access token for the logged-in user. Example: `Access token`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "CreatedDate": "2026-05-07T12:00:00.000Z",
      "Email": [
        {}
      ],
      "EmailVerified": true,
      "ID": "string",
      "IsActive": true,
      "ModifiedDate": "2026-05-07T12:00:00.000Z",
      "ProfileModifiedDate": "2026-05-07T12:00:00.000Z",
      "Provider": "string",
      "Uid": "string",
      "UnverifiedEmail": [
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
| `CreatedDate` | date | When the account was created. |
| `Email` | array<object> | Primary email entries on the profile. |
| `EmailVerified` | boolean | Whether the primary email is verified. |
| `ID` | string | Internal LoginRadius account id. |
| `IsActive` | boolean | Whether the account is active. |
| `ModifiedDate` | date | When the account record was last modified. |
| `ProfileModifiedDate` | date | When the profile was last modified. |
| `Provider` | string | Primary login provider. |
| `Uid` | string | LoginRadius user uid. |
| `UnverifiedEmail` | array<object> | Unverified email entries on the profile. |

## Native endpoint

Through the native LoginRadius API, this operation is `GET /identity/v2/auth/account` (base URL `https://api.loginradius.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-user.md) for the provider-specific parameters and requirements.

