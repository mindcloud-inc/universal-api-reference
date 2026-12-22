# Trust: Remove Testimonial From Widget

Removes a testimonial from a Trust widget.

```
POST https://connect.mindcloud.co/v2/universal/apps/trust/actions/remove-testimonial-from-widget/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Trust `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trust/actions/remove-testimonial-from-widget/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "widgetId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trust/actions/remove-testimonial-from-widget/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "widgetId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The testimonial ID. |
| `widgetId` | string | yes | The widget ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "widgetId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `widgetId` | string |  |

## Native endpoint

Through the native Trust API, this operation is `PUT /testimonial/:id/remove-widget/:widgetId` (base URL `https://api.usetrust.app/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-testimonial-from-widget.md) for the provider-specific parameters and requirements.

