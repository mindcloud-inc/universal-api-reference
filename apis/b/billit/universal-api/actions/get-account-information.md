# Billit: Get Account Information

Retrieves account information for the authenticated Billit user.

```
POST https://connect.mindcloud.co/v2/universal/apps/billit/actions/get-account-information/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Billit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/billit/actions/get-account-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/billit/actions/get-account-information/run', {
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
      "Companies": [
        {}
      ],
      "Email": "ava@example.com",
      "LoginOrRegisterNeeded": true,
      "UserCompanyRoles": [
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
| `Companies` | array<object> | Companies available to the authenticated Billit user. |
| `Email` | string | Billit account email address. |
| `LoginOrRegisterNeeded` | boolean | Whether Billit requires login or registration for the current account. |
| `UserCompanyRoles` | array<object> | Billit company role assignments for the authenticated user. |

## Native endpoint

Through the native Billit API, this operation is `GET /v1/account/accountInformation` (base URL `https://api.sandbox.billit.be`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account-information.md) for the provider-specific parameters and requirements.

