# timeBuzzer: List Webhook Configurations



```
POST https://connect.mindcloud.co/v2/universal/apps/timeBuzzer/actions/list-webhook-configurations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a timeBuzzer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timeBuzzer/actions/list-webhook-configurations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timeBuzzer/actions/list-webhook-configurations/run', {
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
      "active": true,
      "event": "string",
      "id": 1,
      "requestHeaders": [
        {}
      ],
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean | Whether the webhook is active. |
| `event` | string | Webhook event name. |
| `id` | number | Webhook ID. |
| `requestHeaders` | array<object> | Configured request headers sent with the webhook. |
| `url` | string | Webhook target URL. |

## Native endpoint

Through the native timeBuzzer API, this operation is `GET /open-api/webhooks` (base URL `https://my.timebuzzer.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-webhook-configurations.md) for the provider-specific parameters and requirements.

