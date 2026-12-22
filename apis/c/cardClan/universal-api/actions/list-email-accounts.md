# CardClan: List Email Accounts

Retrieves email accounts configured in CardClan workspaces.

```
POST https://connect.mindcloud.co/v2/universal/apps/cardClan/actions/list-email-accounts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CardClan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cardClan/actions/list-email-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cardClan/actions/list-email-accounts/run', {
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
      "_id": "string",
      "choices": [
        {}
      ],
      "key": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string | Owning CardClan user ID for the email-account choice set. |
| `choices` | array<object> | Available sender email-account choices. |
| `key` | string | Response group key. |

## Native endpoint

Through the native CardClan API, this operation is `GET /integration/email-accounts` (base URL `https://app.cardclan.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-email-accounts.md) for the provider-specific parameters and requirements.

