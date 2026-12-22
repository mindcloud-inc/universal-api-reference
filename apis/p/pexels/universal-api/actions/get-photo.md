# Pexels: Get Photo

Retrieves a photo from Pexels by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/pexels/actions/get-photo/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pexels `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pexels/actions/get-photo/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pexels/actions/get-photo/run', {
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
| `id` | number | yes | Numeric Pexels photo ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "alt": "string",
      "avg_color": "string",
      "height": 1,
      "id": 1,
      "liked": true,
      "photographer": "string",
      "photographer_id": 1,
      "photographer_url": "https://example.com",
      "src": {},
      "url": "https://example.com",
      "width": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alt` | string | Photo alt text. |
| `avg_color` | string | Average photo color. |
| `height` | number | Photo height in pixels. |
| `id` | number | Pexels photo ID. |
| `liked` | boolean | Whether the authenticated user liked the photo. |
| `photographer` | string | Photographer name. |
| `photographer_id` | number | Photographer ID. |
| `photographer_url` | string | Photographer profile URL. |
| `src` | object | Image source URLs in multiple sizes. |
| `url` | string | Pexels URL for the photo. |
| `width` | number | Photo width in pixels. |

## Native endpoint

Through the native Pexels API, this operation is `GET /v1/photos/:id` (base URL `https://api.pexels.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-photo.md) for the provider-specific parameters and requirements.

