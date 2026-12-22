# 2Smart Cloud: Show share-link



```
POST https://connect.mindcloud.co/v2/universal/apps/smartCloud/actions/get-share-v1-short-link-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 2Smart Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartCloud/actions/get-share-v1-short-link-by-id/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartCloud/actions/get-share-v1-short-link-by-id/run', {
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
| `id` | string | yes | ID of short link |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active_from": "2026-05-07T12:00:00.000Z",
      "active_to": "2026-05-07T12:00:00.000Z",
      "created": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "is_active": true,
      "link": "https://example.com",
      "name": "Ava Chen",
      "token": {},
      "updated": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active_from` | date | Activation start |
| `active_to` | date | Activation end |
| `created` | date | Creation timestamp |
| `id` | number | Share link identifier |
| `is_active` | boolean | Whether the link is active |
| `link` | string | Share link URL |
| `name` | string | Share link name |
| `token` | object | MQTT token payload |
| `updated` | date | Update timestamp |

## Native endpoint

Through the native 2Smart Cloud API, this operation is `GET /share/v1/short-link/{id}` (base URL `https://cloud.2smart.com/robot/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-share-v1-short-link-by-id.md) for the provider-specific parameters and requirements.

