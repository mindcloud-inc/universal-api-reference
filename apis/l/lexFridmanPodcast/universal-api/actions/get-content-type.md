# Lex Fridman Podcast: Get Content Type

Retrieves a content type from Lex Fridman Podcast.

```
POST https://connect.mindcloud.co/v2/universal/apps/lexFridmanPodcast/actions/get-content-type/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lex Fridman Podcast `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lexFridmanPodcast/actions/get-content-type/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "type": "post"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lexFridmanPodcast/actions/get-content-type/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "type": "post"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | string | yes | The content type slug. Default: `post`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "hasArchive": true,
      "hierarchical": true,
      "name": "Ava Chen",
      "restBase": "string",
      "restNamespace": "Ava Chen",
      "slug": "string",
      "taxonomies": [
        "string"
      ],
      "template": [
        {}
      ],
      "templateLock": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `hasArchive` | boolean |  |
| `hierarchical` | boolean |  |
| `name` | string |  |
| `restBase` | string |  |
| `restNamespace` | string |  |
| `slug` | string |  |
| `taxonomies` | array<string> |  |
| `template` | array<object> |  |
| `templateLock` | boolean |  |

## Native endpoint

Through the native Lex Fridman Podcast API, this operation is `GET /wp-json/wp/v2/types/:type` (base URL `https://lexfridman.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-content-type.md) for the provider-specific parameters and requirements.

