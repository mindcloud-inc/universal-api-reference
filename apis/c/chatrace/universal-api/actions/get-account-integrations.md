# Chatrace: Get Account Integrations

Retrieves account integrations from your Chatrace account.

```
POST https://connect.mindcloud.co/v2/universal/apps/chatrace/actions/get-account-integrations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chatrace `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatrace/actions/get-account-integrations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatrace/actions/get-account-integrations/run', {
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
      "claude": {},
      "deepseek": {},
      "email": {},
      "gemini": {},
      "google_sheets": {},
      "openai": {},
      "xai": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `claude` | object |  |
| `deepseek` | object |  |
| `email` | object |  |
| `gemini` | object |  |
| `google_sheets` | object |  |
| `openai` | object |  |
| `xai` | object |  |

## Native endpoint

Through the native Chatrace API, this operation is `GET /accounts/integrations` (base URL `https://api.chatrace.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account-integrations.md) for the provider-specific parameters and requirements.

