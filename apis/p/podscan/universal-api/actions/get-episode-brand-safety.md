# Podscan: Get Episode Brand Safety

Retrieves episode brand safety details from Podscan.

```
POST https://connect.mindcloud.co/v2/universal/apps/podscan/actions/get-episode-brand-safety/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Podscan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/podscan/actions/get-episode-brand-safety/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "episode": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/podscan/actions/get-episode-brand-safety/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "episode": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `episode` | string | yes | The episode ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assessed_at": "string",
      "categories": [
        {}
      ],
      "episode_id": "string",
      "episode_title": "string",
      "framework": "string",
      "overall_assessment": "string",
      "podcast_id": "string",
      "podcast_name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assessed_at` | string |  |
| `categories` | array<object> |  |
| `episode_id` | string |  |
| `episode_title` | string |  |
| `framework` | string |  |
| `overall_assessment` | string |  |
| `podcast_id` | string |  |
| `podcast_name` | string |  |

## Native endpoint

Through the native Podscan API, this operation is `GET /episodes/{episode}/brand-safety` (base URL `https://podscan.fm/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-episode-brand-safety.md) for the provider-specific parameters and requirements.

