# Deep Infra: Get Current Account



```
POST https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/get-current-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deep Infra `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/get-current-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/get-current-account/run', {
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
      "company": "string",
      "country": "string",
      "display_name": "Ava Chen",
      "email": "ava@example.com",
      "email_verified": true,
      "first_name": "Ava",
      "is_business_account": true,
      "is_team_account": true,
      "last_name": "Chen",
      "name": "Ava Chen",
      "provider": "string",
      "uid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `company` | string | Business account company name. |
| `country` | string | Account country. |
| `display_name` | string | Configured display name. |
| `email` | string | Account email address. |
| `email_verified` | boolean | Whether the email address is verified. |
| `first_name` | string | Account holder first name. |
| `is_business_account` | boolean | Whether the account is a business account. |
| `is_team_account` | boolean | Whether this account belongs to a team. |
| `last_name` | string | Account holder last name. |
| `name` | string | Account holder name. |
| `provider` | string | Identity provider name. |
| `uid` | string | Deep Infra account user identifier. |

## Native endpoint

Through the native Deep Infra API, this operation is `GET /v1/me` (base URL `https://api.deepinfra.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-account.md) for the provider-specific parameters and requirements.

