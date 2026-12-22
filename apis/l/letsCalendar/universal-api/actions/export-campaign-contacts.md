# Let's Calendar: Export Campaign Contacts

Exports campaign contacts from Let's Calendar.

```
POST https://connect.mindcloud.co/v2/universal/apps/letsCalendar/actions/export-campaign-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Let's Calendar `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/letsCalendar/actions/export-campaign-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/letsCalendar/actions/export-campaign-contacts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaignId` | string | yes | The unique identifier of the campaign to export contacts from. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "campaignName": "Ava Chen",
      "downloadUrl": "https://example.com",
      "exportTimestamp": "string",
      "message": "string",
      "totalContacts": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `campaignName` | string |  |
| `downloadUrl` | string |  |
| `exportTimestamp` | string |  |
| `message` | string |  |
| `totalContacts` | number |  |

## Native endpoint

Through the native Let's Calendar API, this operation is `GET campaign/:campaignId/export-contacts` (base URL `https://panel.letscalendar.com/api/lc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/export-campaign-contacts.md) for the provider-specific parameters and requirements.

