# Leadberry: Update Alert Setting



```
POST https://connect.mindcloud.co/v2/universal/apps/leadberry/actions/update-alert-setting/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Leadberry `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadberry/actions/update-alert-setting/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leadberry/actions/update-alert-setting/run', {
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
| `aid` | string | no | Leadberry account ID for the alert view. |
| `alert_setting_id` | string | no | Leadberry alert setting identifier. |
| `alert_url_id` | string | no | Leadberry alert URL identifier. |
| `emails[]` | string | no | Email addresses for the alert. |
| `freq` | string | no | Leadberry alert frequency value. |
| `pid` | string | no | Leadberry profile ID for the alert view. |
| `type` | string | no | Leadberry alert email type, such as default or custom. |
| `url` | string | no | Alert URL value. |
| `wid` | string | no | Leadberry website ID for the alert view. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Leadberry API returns.

## Native endpoint

Through the native Leadberry API, this operation is `POST /data/updateAlertSetting` (base URL `https://app.leadberry.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-alert-setting.md) for the provider-specific parameters and requirements.

