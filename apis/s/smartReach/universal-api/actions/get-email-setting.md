# SmartReach: Get Email Setting

Retrieves an email setting from SmartReach.

```
POST https://connect.mindcloud.co/v2/universal/apps/smartReach/actions/get-email-setting/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SmartReach `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartReach/actions/get-email-setting/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "emailSettingId": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartReach/actions/get-email-setting/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "emailSettingId": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `emailSettingId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "email_setting": {
        "email": "ava@example.com",
        "id": "ava@example.com",
        "service_provider": "ava@example.com"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email_setting.email` | string |  |
| `email_setting.id` | string |  |
| `email_setting.service_provider` | string |  |

## Native endpoint

Through the native SmartReach API, this operation is `GET /email_settings/:email_setting_id` (base URL `https://api.smartreach.io/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-email-setting.md) for the provider-specific parameters and requirements.

