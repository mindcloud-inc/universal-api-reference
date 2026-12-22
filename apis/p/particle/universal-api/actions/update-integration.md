# Particle: Update Integration



```
POST https://connect.mindcloud.co/v2/universal/apps/particle/actions/update-integration/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Particle `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/particle/actions/update-integration/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "event": "mindcloud-test-event",
    "integration_type": "Webhook",
    "integrationId": "0123456789abcdef01234567",
    "requestType": "POST",
    "url": "https://httpbin.org/post"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/particle/actions/update-integration/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "event": "mindcloud-test-event",
      "integration_type": "Webhook",
      "integrationId": "0123456789abcdef01234567",
      "requestType": "POST",
      "url": "https://httpbin.org/post"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `event` | string | yes | Default: `mindcloud-test-event`. |
| `integration_type` | string | yes | Default: `Webhook`. |
| `integrationId` | string | yes | Default: `0123456789abcdef01234567`. |
| `name` | string | no |  |
| `requestType` | string | yes | Default: `POST`. |
| `url` | string | yes | Default: `https://httpbin.org/post`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "event": "string",
      "id": "string",
      "integrationType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `event` | string |  |
| `id` | string |  |
| `integrationType` | string |  |

## Native endpoint

Through the native Particle API, this operation is `PUT /v1/integrations/:integrationId` (base URL `https://api.particle.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-integration.md) for the provider-specific parameters and requirements.

