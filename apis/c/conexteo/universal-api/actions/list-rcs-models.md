# Conexteo: List RCS Models

Finds RCS templates in Conexteo.

```
POST https://connect.mindcloud.co/v2/universal/apps/conexteo/actions/list-rcs-models/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Conexteo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/conexteo/actions/list-rcs-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/conexteo/actions/list-rcs-models/run', {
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
      "card": {},
      "carousel": {},
      "fallback_content": "string",
      "fallback_sender": "string",
      "id": 1,
      "isModel": true,
      "name": "Ava Chen",
      "rcs_type": "string",
      "shorturl": {},
      "text": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `card` | object | Card payload when the model is card-based. |
| `carousel` | object | Carousel payload when the model is carousel-based. |
| `fallback_content` | string | Fallback SMS content. |
| `fallback_sender` | string | Fallback sender. |
| `id` | number | RCS model identifier. |
| `isModel` | boolean | Whether the entry is a reusable model. |
| `name` | string | RCS model name. |
| `rcs_type` | string | RCS content type. |
| `shorturl` | object | Short URL payload when configured. |
| `text` | string | RCS text content. |

## Native endpoint

Through the native Conexteo API, this operation is `GET /models/rcs` (base URL `https://api.conexteo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-rcs-models.md) for the provider-specific parameters and requirements.

