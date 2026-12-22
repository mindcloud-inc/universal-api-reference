# Storyblok: Get Story from Release

Retrieves a Storyblok story from a specific release.

```
POST https://connect.mindcloud.co/v2/universal/apps/storyblok/actions/get-story-from-release/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Storyblok `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/storyblok/actions/get-story-from-release/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "storyId": "home",
    "releaseId": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/storyblok/actions/get-story-from-release/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "storyId": "home",
      "releaseId": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `storyId` | string | yes | The story slug or ID to retrieve from a release. Default: `home`. |
| `releaseId` | string | yes | The release ID to read the story from. Default: `1`. |
| `version` | string | no | Whether to read draft or published content. Default: `draft`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cv": 1,
      "links": [
        {}
      ],
      "rels": [
        {}
      ],
      "story": {
        "content": {},
        "full_slug": "string",
        "id": 1,
        "lang": "string",
        "name": "Ava Chen",
        "release_id": 1,
        "slug": "string",
        "uuid": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cv` | number | The cache version. |
| `links` | array<object> | Resolved links returned by Storyblok. |
| `rels` | array<object> | Resolved relations returned by Storyblok. |
| `story` | object | The requested story from the selected release. |
| `story.content` | object | The story content payload. |
| `story.full_slug` | string | The full story slug. |
| `story.id` | number | The story ID. |
| `story.lang` | string | The story language. |
| `story.name` | string | The story name. |
| `story.release_id` | number | The release ID when present. |
| `story.slug` | string | The story slug. |
| `story.uuid` | string | The story UUID. |

## Native endpoint

Through the native Storyblok API, this operation is `GET /stories/:storyId` (base URL `https://api.storyblok.com/v2/cdn`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-story-from-release.md) for the provider-specific parameters and requirements.

