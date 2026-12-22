# Wikibot: Set Webhook URL

Updates the webhook URL in Wikibot.

```
POST https://connect.mindcloud.co/v2/universal/apps/wikibot/actions/set-webhook-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wikibot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wikibot/actions/set-webhook-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com/webhooks/wikibot"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wikibot/actions/set-webhook-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com/webhooks/wikibot"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | Webhook URL to call for asynchronous results. Example: `https://example.com/webhooks/wikibot`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean | Whether Wikibot accepted the webhook URL update. |

## Native endpoint

Through the native Wikibot API, this operation is `POST /bot/set-webhook-url` (base URL `https://api.wikibot.pro/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/set-webhook-url.md) for the provider-specific parameters and requirements.

