# Veryfi: Get webhooks

Retrieves webhooks from Veryfi.

```
POST https://connect.mindcloud.co/v2/universal/apps/veryfi/actions/get-api-v8-partner-settings-webhooks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Veryfi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/veryfi/actions/get-api-v8-partner-settings-webhooks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/veryfi/actions/get-api-v8-partner-settings-webhooks/run', {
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
      "confirmed": [
        {}
      ],
      "pending": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `confirmed` | array<object> |  |
| `pending` | array<object> |  |

## Native endpoint

Through the native Veryfi API, this operation is `GET /api/v8/partner/settings/webhooks` (base URL `https://api.veryfi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-api-v8-partner-settings-webhooks.md) for the provider-specific parameters and requirements.

