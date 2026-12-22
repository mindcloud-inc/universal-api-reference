# Revel Digital: Get Playlist



```
POST https://connect.mindcloud.co/v2/universal/apps/revelDigital/actions/get-playlist/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Revel Digital `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/revelDigital/actions/get-playlist/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/revelDigital/actions/get-playlist/run', {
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
| `id` | string | yes | Unique identifier of the playlist. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "calculated_duration": 1,
      "created_by_id": "string",
      "created_on": "string",
      "duration": 1,
      "group_id": "string",
      "group_name": "Ava Chen",
      "id": "string",
      "is_random_start": true,
      "modified_by_id": "string",
      "modified_on": "string",
      "name": "Ava Chen",
      "sources": [
        {}
      ],
      "tags": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `calculated_duration` | number |  |
| `created_by_id` | string |  |
| `created_on` | string |  |
| `duration` | number |  |
| `group_id` | string |  |
| `group_name` | string |  |
| `id` | string |  |
| `is_random_start` | boolean |  |
| `modified_by_id` | string |  |
| `modified_on` | string |  |
| `name` | string |  |
| `sources` | array<object> |  |
| `tags` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Revel Digital API, this operation is `GET /playlists/:id` (base URL `https://api.reveldigital.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-playlist.md) for the provider-specific parameters and requirements.

