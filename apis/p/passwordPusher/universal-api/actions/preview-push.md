# Password Pusher: Preview Push

Retrieves a push URL preview from Password Pusher.

```
POST https://connect.mindcloud.co/v2/universal/apps/passwordPusher/actions/preview-push/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Password Pusher `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/passwordPusher/actions/preview-push/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "urlToken": "fkwjfvhall92"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/passwordPusher/actions/preview-push/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "urlToken": "fkwjfvhall92"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `urlToken` | string | yes | The push URL token from the secret URL. Example: `fkwjfvhall92`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `url` | string |  |

## Native endpoint

Through the native Password Pusher API, this operation is `GET /pushes/{{urlToken}}/preview` (base URL `https://eu.pwpush.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/preview-push.md) for the provider-specific parameters and requirements.

