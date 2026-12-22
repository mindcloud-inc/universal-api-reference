# CardClan: Validate Authentication

Retrieves user details for a valid CardClan integration key.

```
POST https://connect.mindcloud.co/v2/universal/apps/cardClan/actions/validate-authentication/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CardClan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cardClan/actions/validate-authentication/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cardClan/actions/validate-authentication/run', {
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
      "message": "string",
      "success": true,
      "user_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string | Authentication result message. |
| `success` | boolean | Whether bearer token authentication succeeded. |
| `user_id` | string | Authenticated CardClan user ID. |

## Native endpoint

Through the native CardClan API, this operation is `GET /integration/auth/validate` (base URL `https://app.cardclan.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-authentication.md) for the provider-specific parameters and requirements.

