# Shotstack: Get Render Status



```
POST https://connect.mindcloud.co/v2/universal/apps/shotstack/actions/get-render-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shotstack `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shotstack/actions/get-render-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shotstack/actions/get-render-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The Shotstack render ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "response": {
        "created": "string",
        "data": {},
        "duration": 1,
        "id": "string",
        "renderTime": 1,
        "status": "string",
        "updated": "string",
        "url": "https://example.com"
      },
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string | Status message returned by Shotstack. |
| `response.created` | string | Creation timestamp. |
| `response.data` | object | Rendered edit payload returned by Shotstack. |
| `response.duration` | number | Duration of the rendered asset in seconds. |
| `response.id` | string | Render identifier. |
| `response.renderTime` | number | Render execution time in milliseconds. |
| `response.status` | string | Current render status. |
| `response.updated` | string | Last update timestamp. |
| `response.url` | string | Temporary render output URL. |
| `success` | boolean | Whether the render status request succeeded. |

## Native endpoint

Through the native Shotstack API, this operation is `GET /edit/v1/render/:id` (base URL `https://api.shotstack.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-render-status.md) for the provider-specific parameters and requirements.

