# Sarbacane: List Webhooks

Retrieves webhooks from your Sarbacane account.

```
POST https://connect.mindcloud.co/v2/universal/apps/sarbacane/actions/list-webhooks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sarbacane `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sarbacane/actions/list-webhooks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sarbacane/actions/list-webhooks/run', {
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
      "accountId": "string",
      "creationDate": "string",
      "displayName": "Ava Chen",
      "id": "string",
      "kinds": [
        "string"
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
| `accountId` | string | Owning account ID. |
| `creationDate` | string | Webhook creation timestamp. |
| `displayName` | string | Webhook display name. |
| `id` | string | Sarbacane webhook ID. |
| `kinds` | array<string> | Subscribed webhook event kinds. |
| `url` | string | Webhook target URL. |

## Native endpoint

Through the native Sarbacane API, this operation is `GET /webhooks` (base URL `https://api.sarbacane.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-webhooks.md) for the provider-specific parameters and requirements.

