# RAYNET CRM: List Webhooks



```
POST https://connect.mindcloud.co/v2/universal/apps/rAYNETCRM/actions/list-webhooks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RAYNET CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rAYNETCRM/actions/list-webhooks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rAYNETCRM/actions/list-webhooks/run', {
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
      "entityFilter": [
        "string"
      ],
      "eventsFilter": [
        "string"
      ],
      "name": "Ava Chen",
      "secretToken": "string",
      "url": "https://example.com",
      "webhookId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `entityFilter` | array<string> | Entity filters applied to the webhook. |
| `eventsFilter` | array<string> | Subscribed webhook event types. |
| `name` | string | Webhook display name. |
| `secretToken` | string | Webhook secret token. |
| `url` | string | Webhook destination URL. |
| `webhookId` | string | Raynet webhook identifier. |

## Native endpoint

Through the native RAYNET CRM API, this operation is `GET webhook/` (base URL `https://app.raynetcrm.com/api/v2/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-webhooks.md) for the provider-specific parameters and requirements.

