# Launch27: Get General Settings

Retrieves general settings from Launch27.

```
POST https://connect.mindcloud.co/v2/universal/apps/launch27/actions/get-general-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Launch27 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/launch27/actions/get-general-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/launch27/actions/get-general-settings/run', {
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
      "addons": [
        {}
      ],
      "google_analytics_id": "string",
      "google_analytics_marketing_id": "string",
      "google_api_key": "string",
      "google_tag_manager_id": "string",
      "intercom_app_id": "string",
      "leads": [
        {}
      ],
      "locales": [
        {}
      ],
      "plans": [
        {}
      ],
      "stripe_public_key": "string",
      "trial_days": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addons` | array<object> |  |
| `google_analytics_id` | string |  |
| `google_analytics_marketing_id` | string |  |
| `google_api_key` | string |  |
| `google_tag_manager_id` | string |  |
| `intercom_app_id` | string |  |
| `leads` | array<object> |  |
| `locales` | array<object> |  |
| `plans` | array<object> |  |
| `stripe_public_key` | string |  |
| `trial_days` | number |  |

## Native endpoint

Through the native Launch27 API, this operation is `GET settings/general` (base URL `https://{{credentials.subdomain}}.launch27.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-general-settings.md) for the provider-specific parameters and requirements.

