# Mailcheck: Rotate API Key



```
POST https://connect.mindcloud.co/v2/universal/apps/mailcheck/actions/rotate-api-key/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mailcheck `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailcheck/actions/rotate-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailcheck/actions/rotate-api-key/run', {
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
      "api_key": "string",
      "message": "string",
      "warning": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `api_key` | string | The newly issued MailCheck API key. |
| `message` | string | Rotation status message. |
| `warning` | string | Warning that the old key has been revoked. |

## Native endpoint

Through the native Mailcheck API, this operation is `POST /v1/account/rotate-key` (base URL `https://api.mailcheck.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/rotate-api-key.md) for the provider-specific parameters and requirements.

