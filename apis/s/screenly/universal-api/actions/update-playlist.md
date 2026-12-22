# Screenly: Update Playlist

Updates an existing playlist in Screenly.

```
POST https://connect.mindcloud.co/v2/universal/apps/screenly/actions/update-playlist/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Screenly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/screenly/actions/update-playlist/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/screenly/actions/update-playlist/run', {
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
| `id` | string | yes |  |
| `isEnabled` | boolean | no |  |
| `predicate` | string | no |  |
| `priority` | number | no |  |
| `title` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assets": [
        {
          "duration": 1,
          "id": "string"
        }
      ],
      "duration": 1,
      "groups": [
        {
          "id": "string",
          "name": "Ava Chen",
          "url": "https://example.com"
        }
      ],
      "id": "string",
      "isEnabled": true,
      "predicate": "string",
      "priority": 1,
      "title": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assets[].duration` | number |  |
| `assets[].id` | string |  |
| `duration` | number |  |
| `groups[].id` | string |  |
| `groups[].name` | string |  |
| `groups[].url` | string |  |
| `id` | string |  |
| `isEnabled` | boolean |  |
| `predicate` | string |  |
| `priority` | number |  |
| `title` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Screenly API, this operation is `PATCH /playlists/:id/` (base URL `https://api.screenlyapp.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-playlist.md) for the provider-specific parameters and requirements.

