# TikTok Conversions: Create Pixel Event

Creates a Pixel event definition in TikTok Conversions.

```
POST https://connect.mindcloud.co/v2/universal/apps/tikTokConversions/actions/create-pixel-event/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TikTok Conversions `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tikTokConversions/actions/create-pixel-event/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "advertiser_id": "string",
    "pixel_id": "string",
    "pixel_events[].event_type": "string",
    "pixel_events[].event_name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tikTokConversions/actions/create-pixel-event/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "advertiser_id": "string",
      "pixel_id": "string",
      "pixel_events[].event_type": "string",
      "pixel_events[].event_name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `advertiser_id` | string | yes |  |
| `pixel_id` | string | yes |  |
| `pixel_events[].event_type` | string | yes |  |
| `pixel_events[].event_name` | string | yes |  |
| `pixel_events[].event_id` | string | no |  |
| `pixel_events[].currency` | string | no |  |
| `pixel_events[].currency_value` | number | no |  |
| `pixel_events[].statistic_type` | string | no |  |
| `pixel_events[].rules[].trigger` | string | no |  |
| `pixel_events[].rules[].operator` | string | no |  |
| `pixel_events[].rules[].value` | string | no |  |
| `pixel_events[].rules[].variable` | string | no |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pixel_events[].event_code` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "data": {},
      "message": "string",
      "request_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number |  |
| `data` | object |  |
| `message` | string |  |
| `request_id` | string |  |

## Native endpoint

Through the native TikTok Conversions API, this operation is `POST /open_api/v1.3/pixel/event/create/` (base URL `https://business-api.tiktok.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-pixel-event.md) for the provider-specific parameters and requirements.

