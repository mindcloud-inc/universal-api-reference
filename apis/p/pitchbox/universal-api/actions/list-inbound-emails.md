# Pitchbox: List Inbound Emails



```
POST https://connect.mindcloud.co/v2/universal/apps/pitchbox/actions/list-inbound-emails/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pitchbox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pitchbox/actions/list-inbound-emails/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pitchbox/actions/list-inbound-emails/run', {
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
      "createdAt": "2026-05-07T12:00:00.000Z",
      "emailAccount": {
        "id": 1,
        "name": "ava@example.com"
      },
      "fromEmail": "ava@example.com",
      "fromName": "Ava Chen",
      "id": 1,
      "opportunity": {
        "id": 1,
        "milestone": "string",
        "name": "Ava Chen",
        "url": "https://example.com"
      },
      "project": {
        "id": 1,
        "name": "Ava Chen"
      },
      "snoozeUntil": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "subject": "string",
      "toEmail": "ava@example.com",
      "toName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `emailAccount.id` | number |  |
| `emailAccount.name` | string |  |
| `fromEmail` | string |  |
| `fromName` | string |  |
| `id` | number |  |
| `opportunity.id` | number |  |
| `opportunity.milestone` | string |  |
| `opportunity.name` | string |  |
| `opportunity.url` | string |  |
| `project.id` | number |  |
| `project.name` | string |  |
| `snoozeUntil` | date |  |
| `status` | string |  |
| `subject` | string |  |
| `toEmail` | string |  |
| `toName` | string |  |

## Native endpoint

Through the native Pitchbox API, this operation is `GET /api/inbound_emails` (base URL `https://apiv2.pitchbox.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-inbound-emails.md) for the provider-specific parameters and requirements.

