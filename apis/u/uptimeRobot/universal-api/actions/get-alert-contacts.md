# UptimeRobot: Get Alert Contacts

Retrieves alert contacts and details from UptimeRobot.

```
POST https://connect.mindcloud.co/v2/universal/apps/uptimeRobot/actions/get-alert-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UptimeRobot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uptimeRobot/actions/get-alert-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uptimeRobot/actions/get-alert-contacts/run', {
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
| `alert_contacts` | string | no | Optional dash-separated alert contact IDs to filter. |
| `offset` | number | no | Pagination offset. |
| `limit` | number | no | Pagination limit, max 50. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "alert_contacts": [
        {}
      ],
      "limit": 1,
      "offset": 1,
      "stat": "string",
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alert_contacts` | array<object> |  |
| `limit` | number |  |
| `offset` | number |  |
| `stat` | string |  |
| `total` | number |  |

## Native endpoint

Through the native UptimeRobot API, this operation is `POST /getAlertContacts` (base URL `https://api.uptimerobot.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-alert-contacts.md) for the provider-specific parameters and requirements.

