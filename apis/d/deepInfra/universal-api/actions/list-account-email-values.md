# Deep Infra: List Account Email Values



```
POST https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/list-account-email-values/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deep Infra `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/list-account-email-values/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/list-account-email-values/run', {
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
      "primary": true,
      "status": "string",
      "verified": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string | Account email value. |
| `primary` | boolean | Whether this is the primary email address. |
| `status` | string | Email verification or account status. |
| `verified` | boolean | Whether the email value is verified. |

## Native endpoint

Through the native Deep Infra API, this operation is `GET /v1/me/emails` (base URL `https://api.deepinfra.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-account-email-values.md) for the provider-specific parameters and requirements.

