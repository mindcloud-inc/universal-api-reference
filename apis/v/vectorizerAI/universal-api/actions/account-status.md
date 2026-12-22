# Vectorizer AI: Account Status



```
POST https://connect.mindcloud.co/v2/universal/apps/vectorizerAI/actions/account-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vectorizer AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vectorizerAI/actions/account-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vectorizerAI/actions/account-status/run', {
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
      "credits": 1,
      "subscriptionPlan": "string",
      "subscriptionState": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `credits` | number | The number of API credits left in the account. |
| `subscriptionPlan` | string | The subscription plan you are currently subscribed to, or none. |
| `subscriptionState` | string | The current subscription state. |

## Native endpoint

Through the native Vectorizer AI API, this operation is `GET /account` (base URL `https://api.vectorizer.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/account-status.md) for the provider-specific parameters and requirements.

