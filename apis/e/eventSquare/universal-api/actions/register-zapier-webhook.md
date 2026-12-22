# EventSquare: Register Zapier Webhook

Registers a Zapier webhook in EventSquare.

```
POST https://connect.mindcloud.co/v2/universal/apps/eventSquare/actions/register-zapier-webhook/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EventSquare `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eventSquare/actions/register-zapier-webhook/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "type": "0",
    "url": "https://example.com/webhooks/eventsquare"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eventSquare/actions/register-zapier-webhook/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "type": "0",
      "url": "https://example.com/webhooks/eventsquare"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | string | yes | The EventSquare trigger type to register a webhook for. One of: `0`. |
| `url` | string | yes | The public URL EventSquare should call when the selected trigger fires. Example: `https://example.com/webhooks/eventsquare`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `status` | string | Success status returned after the webhook is registered. |

## Native endpoint

Through the native EventSquare API, this operation is `POST /1.0/integrations/zapier/triggers` (base URL `https://api.eventsquare.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/register-zapier-webhook.md) for the provider-specific parameters and requirements.

