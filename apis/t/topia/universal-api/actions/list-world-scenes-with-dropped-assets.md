# Topia: List World Scenes With Dropped Assets

Retrieves scenes and dropped assets from a Topia world.

```
POST https://connect.mindcloud.co/v2/universal/apps/topia/actions/list-world-scenes-with-dropped-assets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Topia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/topia/actions/list-world-scenes-with-dropped-assets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "urlSlug": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/topia/actions/list-world-scenes-with-dropped-assets/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "urlSlug": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `urlSlug` | string | yes | The Topia world slug. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "created": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "height": 1,
      "id": "string",
      "name": "Ava Chen",
      "topiaKit": true,
      "urlSlug": "https://example.com",
      "width": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `created` | date |  |
| `description` | string |  |
| `height` | number |  |
| `id` | string |  |
| `name` | string |  |
| `topiaKit` | boolean |  |
| `urlSlug` | string |  |
| `width` | number |  |

## Native endpoint

Through the native Topia API, this operation is `GET /v1/world/:urlSlug/scenes-with-dropped-assets` (base URL `https://api.topia.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-world-scenes-with-dropped-assets.md) for the provider-specific parameters and requirements.

