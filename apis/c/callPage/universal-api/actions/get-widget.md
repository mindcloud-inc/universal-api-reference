# CallPage: Get Widget

Retrieves a single widget from CallPage.

```
POST https://connect.mindcloud.co/v2/universal/apps/callPage/actions/get-widget/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CallPage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/callPage/actions/get-widget/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "widgetId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/callPage/actions/get-widget/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "widgetId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `widgetId` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assignments": [
        {}
      ],
      "call_requests_count": 1,
      "company_sms_name": "Ava Chen",
      "description": "string",
      "enabled": true,
      "id": 1,
      "installation_status": 1,
      "installed_at": "string",
      "locale_code": "string",
      "url": "https://example.com",
      "widget_code": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assignments` | array<object> |  |
| `call_requests_count` | number |  |
| `company_sms_name` | string |  |
| `description` | string |  |
| `enabled` | boolean |  |
| `id` | number |  |
| `installation_status` | number |  |
| `installed_at` | string |  |
| `locale_code` | string |  |
| `url` | string |  |
| `widget_code` | string |  |

## Native endpoint

Through the native CallPage API, this operation is `GET /widgets/get` (base URL `https://core.callpage.io/api/v1/external`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-widget.md) for the provider-specific parameters and requirements.

