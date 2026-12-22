# DataForB2B: Get Webhook Subscription

Retrieves a webhook subscription from DataForB2B.

```
POST https://connect.mindcloud.co/v2/universal/apps/dataForB2B/actions/get-webhook-subscription/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DataForB2B `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataForB2B/actions/get-webhook-subscription/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataForB2B/actions/get-webhook-subscription/run', {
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
      "created_at": "string",
      "event_types": [
        "string"
      ],
      "id": 1,
      "monitored_profiles": [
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
| `active` | boolean |  |
| `created_at` | string |  |
| `event_types` | array<string> |  |
| `id` | number |  |
| `monitored_profiles` | array<object> |  |
| `url` | string |  |

## Native endpoint

Through the native DataForB2B API, this operation is `GET /webhooks` (base URL `https://api.dataforb2b.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-webhook-subscription.md) for the provider-specific parameters and requirements.

