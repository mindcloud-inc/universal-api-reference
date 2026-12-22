# Locu: Rotate Webhook Secret

Updates a webhook by rotating its secret in Locu.

```
POST https://connect.mindcloud.co/v2/universal/apps/locu/actions/rotate-webhook-secret/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Locu `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/locu/actions/rotate-webhook-secret/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/locu/actions/rotate-webhook-secret/run', {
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
| `id` | string | yes | Webhook ID to rotate the secret for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "secret": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `secret` | string |  |

## Native endpoint

Through the native Locu API, this operation is `POST /webhooks/:id/rotate-secret` (base URL `https://api.locu.app/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/rotate-webhook-secret.md) for the provider-specific parameters and requirements.

