# CloudContactAI: Get Campaign Message Stats



```
POST https://connect.mindcloud.co/v2/universal/apps/cloudContactAI/actions/get-campaign-message-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CloudContactAI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudContactAI/actions/get-campaign-message-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudContactAI/actions/get-campaign-message-stats/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaignId` | string | no | The campaign ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clientId": 1,
      "error": 1,
      "incoming": 1,
      "pending": 1,
      "requeueable": 1,
      "segments": 1,
      "sending": 1,
      "sent": 1,
      "sentAt": "2026-05-07T12:00:00.000Z",
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clientId` | number |  |
| `error` | number |  |
| `incoming` | number |  |
| `pending` | number |  |
| `requeueable` | number |  |
| `segments` | number |  |
| `sending` | number |  |
| `sent` | number |  |
| `sentAt` | date |  |
| `total` | number |  |

## Native endpoint

Through the native CloudContactAI API, this operation is `GET api/v2/messages/campaign/:campaignId/stats` (base URL `https://core.cloudcontactai.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-campaign-message-stats.md) for the provider-specific parameters and requirements.

