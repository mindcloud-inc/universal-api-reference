# Campaign Monitor: List Scheduled Campaigns

Retrieves scheduled campaigns for a Campaign Monitor client.

```
POST https://connect.mindcloud.co/v2/universal/apps/campaignMonitor/actions/list-scheduled-campaigns/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Campaign Monitor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/campaignMonitor/actions/list-scheduled-campaigns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "clientId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/campaignMonitor/actions/list-scheduled-campaigns/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "clientId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `clientId` | string | yes | Campaign Monitor client identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "campaignId": "string",
      "dateCreated": "string",
      "dateScheduled": "string",
      "fromEmail": "ava@example.com",
      "fromName": "Ava Chen",
      "name": "Ava Chen",
      "previewTextUrl": "https://example.com",
      "previewUrl": "https://example.com",
      "replyTo": "string",
      "scheduledTimeZone": "string",
      "subject": "string",
      "tags": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `campaignId` | string | Campaign Monitor campaign identifier. |
| `dateCreated` | string | Date the scheduled campaign was originally created. |
| `dateScheduled` | string | Scheduled send date for the campaign. |
| `fromEmail` | string | Sender email address for the scheduled campaign. |
| `fromName` | string | Sender name for the scheduled campaign. |
| `name` | string | Scheduled campaign name. |
| `previewTextUrl` | string | Hosted plain-text preview URL for the scheduled campaign. |
| `previewUrl` | string | Hosted preview URL for the scheduled campaign. |
| `replyTo` | string | Reply-to email address for the scheduled campaign. |
| `scheduledTimeZone` | string | Timezone used for the scheduled send. |
| `subject` | string | Scheduled campaign subject line. |
| `tags` | array<string> | Tags associated with the scheduled campaign. |

## Native endpoint

Through the native Campaign Monitor API, this operation is `GET /clients/:clientId/scheduled.json` (base URL `https://api.createsend.com/api/v3.3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-scheduled-campaigns.md) for the provider-specific parameters and requirements.

