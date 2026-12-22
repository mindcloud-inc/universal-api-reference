# SmartReach: Get Campaign Channel Settings

Retrieves campaign channel settings from SmartReach.

```
POST https://connect.mindcloud.co/v2/universal/apps/smartReach/actions/get-campaign-channel-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SmartReach `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartReach/actions/get-campaign-channel-settings/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartReach/actions/get-campaign-channel-settings/run', {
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
| `campaignId` | string | yes | ID of campaign |

## Response

```json
{
  "success": true,
  "data": [
    {
      "channel_settings": {
        "call_settings": [
          {
            "id": "string"
          }
        ],
        "email_settings": [
          {
            "id": "ava@example.com"
          }
        ],
        "general_settings": [
          {
            "id": "string"
          }
        ]
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `channel_settings.call_settings[].id` | string |  |
| `channel_settings.email_settings[].id` | string |  |
| `channel_settings.general_settings[].id` | string |  |

## Native endpoint

Through the native SmartReach API, this operation is `GET /campaigns/:campaign_id/channel_settings` (base URL `https://api.smartreach.io/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-campaign-channel-settings.md) for the provider-specific parameters and requirements.

