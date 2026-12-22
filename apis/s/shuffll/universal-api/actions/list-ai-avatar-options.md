# Shuffll: List AI Avatar Options

Retrieves AI avatar options from Shuffll.

```
POST https://connect.mindcloud.co/v2/universal/apps/shuffll/actions/list-ai-avatar-options/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shuffll `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shuffll/actions/list-ai-avatar-options/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shuffll/actions/list-ai-avatar-options/run', {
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
      "aiAvatarOptions": [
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
| `aiAvatarOptions` | array<object> | AI avatar choices. |

## Native endpoint

Through the native Shuffll API, this operation is `GET /auth/config/ai_avatar_options` (base URL `https://api.shuffll.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-ai-avatar-options.md) for the provider-specific parameters and requirements.

