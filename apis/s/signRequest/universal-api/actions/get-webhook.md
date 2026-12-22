# SignRequest: Get Webhook



```
POST https://connect.mindcloud.co/v2/universal/apps/signRequest/actions/get-webhook/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SignRequest `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signRequest/actions/get-webhook/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uuid": "2cb9cc24-7b5e-4d30-9e3f-5fbf3a9f4dc9"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/signRequest/actions/get-webhook/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uuid": "2cb9cc24-7b5e-4d30-9e3f-5fbf3a9f4dc9"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uuid` | string | yes | Example: `2cb9cc24-7b5e-4d30-9e3f-5fbf3a9f4dc9`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "callbackUrl": "https://example.com",
      "created": "2026-05-07T12:00:00.000Z",
      "eventType": "string",
      "integration": "string",
      "name": "Ava Chen",
      "url": "https://example.com",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `callbackUrl` | string |  |
| `created` | date |  |
| `eventType` | string |  |
| `integration` | string |  |
| `name` | string |  |
| `url` | string |  |
| `uuid` | string |  |

## Native endpoint

Through the native SignRequest API, this operation is `GET /webhooks/:uuid/` (base URL `https://signrequest.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-webhook.md) for the provider-specific parameters and requirements.

