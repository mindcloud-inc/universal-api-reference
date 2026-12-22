# RecurPost: List Social Accounts

Retrieves social accounts from RecurPost.

```
POST https://connect.mindcloud.co/v2/universal/apps/recurPost/actions/list-social-accounts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RecurPost `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recurPost/actions/list-social-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/recurPost/actions/list-social-accounts/run', {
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
      "social_accounts": [
        {}
      ],
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |
| `social_accounts` | array<object> |  |
| `status` | number |  |

## Native endpoint

Through the native RecurPost API, this operation is `POST /api/social_account_list` (base URL `https://social.recurpost.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-social-accounts.md) for the provider-specific parameters and requirements.

