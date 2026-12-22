# Recut URL Shortener: Get Link

Retrieves link details from Recut URL Shortener.

```
POST https://connect.mindcloud.co/v2/universal/apps/recutURLShortener/actions/get-link/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Recut URL Shortener `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recutURLShortener/actions/get-link/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/recutURLShortener/actions/get-link/run', {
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
| `id` | number | yes | Link ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "alias": "string",
      "date": "string",
      "description": "string",
      "device": {},
      "expiry": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "location": {},
      "longurl": "https://example.com",
      "shorturl": "https://example.com",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alias` | string | Short link alias. |
| `date` | string | Creation timestamp. |
| `description` | string | Link description. |
| `device` | object | Device-targeting map. |
| `expiry` | date | Expiration timestamp. |
| `id` | number | Link ID. |
| `location` | object | Geo-targeting location map. |
| `longurl` | string | Destination URL. |
| `shorturl` | string | Short URL. |
| `title` | string | Resolved page title. |

## Native endpoint

Through the native Recut URL Shortener API, this operation is `GET /url/:id` (base URL `https://app.recut.in/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-link.md) for the provider-specific parameters and requirements.

