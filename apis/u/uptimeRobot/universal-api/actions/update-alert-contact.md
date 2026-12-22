# UptimeRobot: Update Alert Contact

Updates an existing alert contact in UptimeRobot.

```
POST https://connect.mindcloud.co/v2/universal/apps/uptimeRobot/actions/update-alert-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UptimeRobot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uptimeRobot/actions/update-alert-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uptimeRobot/actions/update-alert-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | ID of the alert contact to update. |
| `friendly_name` | string | no | Optional new display name. |
| `value` | string | no | Optional new destination value. Legacy docs allow this for web-hook contacts. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "alert_contact": {},
      "stat": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alert_contact` | object |  |
| `stat` | string |  |

## Native endpoint

Through the native UptimeRobot API, this operation is `POST /editAlertContact` (base URL `https://api.uptimerobot.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-alert-contact.md) for the provider-specific parameters and requirements.

