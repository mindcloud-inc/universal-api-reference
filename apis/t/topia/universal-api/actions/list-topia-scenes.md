# Topia: List Topia Scenes

Retrieves Topia-provided scenes from the shared library.

```
POST https://connect.mindcloud.co/v2/universal/apps/topia/actions/list-topia-scenes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Topia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/topia/actions/list-topia-scenes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/topia/actions/list-topia-scenes/run', {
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

Through the native Topia API, this operation is `GET /v1/scenes/topia-scenes` (base URL `https://api.topia.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-topia-scenes.md) for the provider-specific parameters and requirements.

