# Password.link: View Secret



```
POST https://connect.mindcloud.co/v2/universal/apps/passwordlink/actions/view-secret/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Password.link `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/passwordlink/actions/view-secret/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/passwordlink/actions/view-secret/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Password.link secret identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ciphertext": "string",
      "id": "string",
      "message": "string",
      "passwordPartPrivate": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ciphertext` | string | The ciphertext of the secret. |
| `id` | string | The secret ID. |
| `message` | string | The message for the secret, if set. |
| `passwordPartPrivate` | string | The private password part of the secret. |

## Native endpoint

Through the native Password.link API, this operation is `GET /secrets/:id` (base URL `https://password.link/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/view-secret.md) for the provider-specific parameters and requirements.

