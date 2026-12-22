# TouchBasePro: List Scheduled Campaigns

Retrieves scheduled campaigns from TouchBasePro.

```
POST https://connect.mindcloud.co/v2/universal/apps/touchBasePro/actions/list-scheduled-campaigns/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TouchBasePro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/touchBasePro/actions/list-scheduled-campaigns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/touchBasePro/actions/list-scheduled-campaigns/run', {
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
      "campaignId": "string",
      "dateCreated": "2026-05-07T12:00:00.000Z",
      "dateScheduled": "2026-05-07T12:00:00.000Z",
      "fromEmail": "ava@example.com",
      "fromName": "Ava Chen",
      "name": "Ava Chen",
      "previewTextUrl": "https://example.com",
      "previewUrl": "https://example.com",
      "replyTo": "string",
      "scheduledTimeZone": "string",
      "subject": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `campaignId` | string |  |
| `dateCreated` | date |  |
| `dateScheduled` | date |  |
| `fromEmail` | string |  |
| `fromName` | string |  |
| `name` | string |  |
| `previewTextUrl` | string |  |
| `previewUrl` | string |  |
| `replyTo` | string |  |
| `scheduledTimeZone` | string |  |
| `subject` | string |  |

## Native endpoint

Through the native TouchBasePro API, this operation is `GET /email/clients/scheduled` (base URL `https://api.touchbasepro.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-scheduled-campaigns.md) for the provider-specific parameters and requirements.

