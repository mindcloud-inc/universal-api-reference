# Didit: Update Webhook Configuration

Updates the webhook configuration in Didit.

```
POST https://connect.mindcloud.co/v2/universal/apps/didit/actions/update-webhook-configuration/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Didit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/didit/actions/update-webhook-configuration/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/didit/actions/update-webhook-configuration/run', {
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
      "captureMethod": "string",
      "dataRetentionMonths": 1,
      "secretSharedKey": "string",
      "webhookUrl": "https://example.com",
      "webhookVersion": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `captureMethod` | string |  |
| `dataRetentionMonths` | number |  |
| `secretSharedKey` | string |  |
| `webhookUrl` | string |  |
| `webhookVersion` | string |  |

## Native endpoint

Through the native Didit API, this operation is `PATCH /webhook/` (base URL `https://verification.didit.me/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-webhook-configuration.md) for the provider-specific parameters and requirements.

