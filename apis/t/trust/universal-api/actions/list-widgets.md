# Trust: List Widgets

Retrieves testimonial widgets from Trust.

```
POST https://connect.mindcloud.co/v2/universal/apps/trust/actions/list-widgets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Trust `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trust/actions/list-widgets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trust/actions/list-widgets/run', {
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
      "testimonialWidgets": [
        {
          "active": true,
          "description": "string",
          "name": "Ava Chen",
          "type": "string",
          "widgetId": "string",
          "workspaceId": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `testimonialWidgets` | array<object> |  |
| `testimonialWidgets[].active` | boolean |  |
| `testimonialWidgets[].description` | string |  |
| `testimonialWidgets[].name` | string |  |
| `testimonialWidgets[].type` | string |  |
| `testimonialWidgets[].widgetId` | string |  |
| `testimonialWidgets[].workspaceId` | string |  |

## Native endpoint

Through the native Trust API, this operation is `GET /widgets` (base URL `https://api.usetrust.app/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-widgets.md) for the provider-specific parameters and requirements.

